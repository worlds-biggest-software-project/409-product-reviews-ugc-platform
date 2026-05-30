# Data Model Suggestion 3: Hybrid Relational + JSONB/Document Approach

> Project: 409 — Product Reviews & UGC Platform
> Approach: PostgreSQL with strategic JSONB columns for flexible, semi-structured data

---

## Summary

A pragmatic hybrid that uses PostgreSQL's relational strengths for core entities with well-known structure (reviews, products, reviewers, moderation decisions) while leveraging JSONB columns for data that varies by tenant, product category, or integration — such as custom attribute rubrics, tenant-specific settings, commerce platform metadata, and AI analysis outputs. This approach captures the referential integrity benefits of normalised relational design where it matters most (compliance, syndication, identity) while avoiding the schema rigidity that makes normalised approaches painful for a multi-tenant platform where every merchant has different product categories, attribute requirements, and widget configurations.

---

## Key Entities and Relationships

### Design Philosophy

The hybrid model applies a simple rule: **use relational columns for data that is queried, joined, indexed, or constrained; use JSONB for data that is stored, displayed, or passed through.** This avoids the common anti-pattern of putting everything in JSONB (losing queryability) or normalising everything into tables (losing flexibility).

```
Relational (columns + FK):          JSONB (flexible payload):
  review.id                           review.attributes (category-specific scores)
  review.product_id                   review.submission_metadata (device, referrer, etc.)
  review.reviewer_id                  review.ai_analysis (sentiment, themes, tags)
  review.rating                       product.custom_fields (tenant-specific)
  review.status                       tenant.settings (widget config, moderation rules)
  review.created_at                   moderation_decision.context (model outputs, scores)
  review.verified_purchase            review_media.ai_classification (tags, objects, etc.)
  moderation_decision.decision        syndication_entry.partner_metadata
  moderation_decision.source
```

### Core Schema

```sql
-- Tenant with flexible settings
CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) UNIQUE NOT NULL,
    plan            VARCHAR(50) DEFAULT 'free',
    -- Flexible tenant configuration
    settings        JSONB NOT NULL DEFAULT '{}'::jsonb,
    /*  settings example:
        {
          "moderation": {
            "auto_approve_threshold": 0.95,
            "require_human_review": false,
            "blocked_words": ["competitor_name"]
          },
          "collection": {
            "request_delay_hours": 72,
            "reminder_enabled": true,
            "channels": ["email", "sms"]
          },
          "widget": {
            "theme": "dark",
            "show_media": true,
            "attributes_enabled": true
          },
          "integrations": {
            "shopify": { "shop_domain": "mystore.myshopify.com" },
            "klaviyo": { "list_id": "abc123" }
          }
        }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Attribute rubric definitions per tenant/category
CREATE TABLE attribute_rubric (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    category_match  VARCHAR(255),                  -- Product category this applies to (null = default)
    attributes      JSONB NOT NULL,
    /*  attributes example:
        [
          {
            "name": "fit",
            "label": "Fit",
            "type": "scale",        -- scale, select, boolean
            "options": ["Runs small", "True to size", "Runs large"],
            "required": true
          },
          {
            "name": "quality",
            "label": "Quality",
            "type": "scale",
            "min": 1, "max": 5,
            "required": true
          },
          {
            "name": "would_recommend",
            "label": "Would you recommend?",
            "type": "boolean",
            "required": false
          }
        ]
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, category_match)
);

-- Product with flexible custom fields
CREATE TABLE product (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    external_id     VARCHAR(255) NOT NULL,
    title           VARCHAR(500) NOT NULL,
    category        VARCHAR(255),
    image_url       TEXT,
    status          VARCHAR(20) DEFAULT 'active',
    -- Standard identifiers as relational for syndication joins
    gtin            VARCHAR(14),
    upc             VARCHAR(12),
    mpn             VARCHAR(100),
    brand           VARCHAR(255),
    -- Flexible product metadata from commerce platform
    custom_fields   JSONB DEFAULT '{}'::jsonb,
    /*  custom_fields example:
        {
          "shopify_handle": "blue-running-shoe",
          "variant_ids": ["v1", "v2", "v3"],
          "tags": ["running", "athletic", "new-arrival"],
          "price": {"amount": "89.99", "currency": "USD"},
          "vendor": "Nike"
        }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, external_id)
);
CREATE INDEX idx_product_gtin ON product(gtin) WHERE gtin IS NOT NULL;
CREATE INDEX idx_product_upc ON product(upc) WHERE upc IS NOT NULL;

-- Reviewer
CREATE TABLE reviewer (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           VARCHAR(255),
    display_name    VARCHAR(100),
    external_id     VARCHAR(255),
    verified        BOOLEAN DEFAULT FALSE,
    locale          VARCHAR(10),
    -- Consent tracked as JSONB for flexibility across jurisdictions
    consent         JSONB DEFAULT '{}'::jsonb,
    /*  consent example:
        {
          "publication": {"granted": true, "at": "2026-01-15T10:30:00Z", "ip": "1.2.3.4"},
          "data_processing": {"granted": true, "at": "2026-01-15T10:30:00Z"},
          "marketing": {"granted": false}
        }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email)
);

-- Review request
CREATE TABLE review_request (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    reviewer_id     UUID NOT NULL REFERENCES reviewer(id),
    product_id      UUID NOT NULL REFERENCES product(id),
    order_id        VARCHAR(255) NOT NULL,
    order_date      TIMESTAMPTZ NOT NULL,
    channel         VARCHAR(20) NOT NULL,
    token           VARCHAR(255) UNIQUE NOT NULL,
    status          VARCHAR(20) DEFAULT 'pending',
    -- Order and delivery context from commerce platform
    order_context   JSONB DEFAULT '{}'::jsonb,
    /*  order_context example:
        {
          "delivery_date": "2026-01-20",
          "shipping_method": "express",
          "line_items": [{"sku": "ABC-123", "qty": 2}],
          "total": "179.98"
        }
    */
    sent_at         TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Core review: relational for queryable fields, JSONB for flexible payloads
CREATE TABLE review (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    product_id      UUID NOT NULL REFERENCES product(id),
    reviewer_id     UUID NOT NULL REFERENCES reviewer(id),
    request_id      UUID REFERENCES review_request(id),
    
    -- Relational: queried, filtered, aggregated, indexed
    rating          SMALLINT NOT NULL CHECK (rating BETWEEN 1 AND 5),
    title           VARCHAR(300),
    body            TEXT NOT NULL,
    locale          VARCHAR(10),
    verified_purchase BOOLEAN DEFAULT FALSE,
    incentivised    BOOLEAN DEFAULT FALSE,
    incentive_type  VARCHAR(50),
    status          VARCHAR(20) DEFAULT 'pending',
    published_at    TIMESTAMPTZ,
    helpful_count   INTEGER DEFAULT 0,
    unhelpful_count INTEGER DEFAULT 0,
    
    -- JSONB: category-specific attribute scores (varies per tenant/category)
    attributes      JSONB DEFAULT '[]'::jsonb,
    /*  attributes example:
        [
          {"name": "fit", "score": 3, "label": "True to size"},
          {"name": "quality", "score": 4},
          {"name": "would_recommend", "value": true}
        ]
    */
    
    -- JSONB: AI analysis results (appended as AI processes the review)
    ai_analysis     JSONB DEFAULT '{}'::jsonb,
    /*  ai_analysis example:
        {
          "sentiment": "positive",
          "sentiment_score": 0.87,
          "themes": ["durability", "comfort", "value"],
          "toxicity_score": 0.02,
          "fake_probability": 0.05,
          "language_detected": "en",
          "summary_contribution": "Comfortable and durable for daily running.",
          "photo_tags": [
            {"media_id": "m1", "tags": ["lifestyle", "outdoor"]},
            {"media_id": "m2", "tags": ["product_detail", "sole"]}
          ]
        }
    */
    
    -- JSONB: submission metadata (device, context, etc.)
    submission_meta JSONB DEFAULT '{}'::jsonb,
    /*  submission_meta example:
        {
          "ip": "1.2.3.4",
          "user_agent": "Mozilla/5.0...",
          "device_type": "mobile",
          "submission_source": "post_purchase_email",
          "form_version": "v3.2",
          "time_to_complete_seconds": 145
        }
    */
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Relational indexes on columns that are filtered/sorted
CREATE INDEX idx_review_product_status ON review(product_id, status, published_at DESC);
CREATE INDEX idx_review_tenant_status ON review(tenant_id, status, created_at DESC);
CREATE INDEX idx_review_rating ON review(product_id, rating) WHERE status = 'approved';
CREATE INDEX idx_review_verified ON review(product_id, verified_purchase) WHERE status = 'approved';

-- GIN index on JSONB for attribute queries
CREATE INDEX idx_review_attributes ON review USING GIN (attributes jsonb_path_ops);
-- GIN index for AI theme queries
CREATE INDEX idx_review_ai_themes ON review USING GIN ((ai_analysis -> 'themes'));

-- Full-text search on review content
ALTER TABLE review ADD COLUMN search_vector tsvector
    GENERATED ALWAYS AS (
        setweight(to_tsvector('english', coalesce(title, '')), 'A') ||
        setweight(to_tsvector('english', body), 'B')
    ) STORED;
CREATE INDEX idx_review_search ON review USING GIN (search_vector);

-- Review media
CREATE TABLE review_media (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    review_id       UUID NOT NULL REFERENCES review(id) ON DELETE CASCADE,
    media_type      VARCHAR(10) NOT NULL,
    storage_url     TEXT NOT NULL,
    thumbnail_url   TEXT,
    sort_order      SMALLINT DEFAULT 0,
    moderation_status VARCHAR(20) DEFAULT 'pending',
    -- AI classification as JSONB (varies by model version)
    ai_classification JSONB DEFAULT '{}'::jsonb,
    /*  ai_classification example:
        {
          "tags": ["lifestyle", "outdoor", "person_present"],
          "nsfw_score": 0.01,
          "brand_safety": "safe",
          "pii_detected": false,
          "objects": ["shoe", "grass", "person"],
          "quality_score": 0.85,
          "model": "review-image-classifier-v2.1"
        }
    */
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Moderation decisions: relational for audit, JSONB for AI model outputs
CREATE TABLE moderation_decision (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    review_id       UUID NOT NULL REFERENCES review(id),
    decision        VARCHAR(20) NOT NULL,
    decision_source VARCHAR(20) NOT NULL,
    moderator_id    UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- Full AI model context (varies per model version, not queried relationally)
    context         JSONB DEFAULT '{}'::jsonb
    /*  context example:
        {
          "model": "moderation-v3.1",
          "scores": {
            "toxicity": 0.02,
            "spam": 0.88,
            "fake": 0.12,
            "off_topic": 0.05
          },
          "confidence": 0.92,
          "reasons": ["spam_detected"],
          "matched_rules": ["rule_7_link_density"],
          "processing_time_ms": 145,
          "human_notes": "Confirmed spam — contains affiliate links"
        }
    */
);
CREATE INDEX idx_moderation_review ON moderation_decision(review_id, created_at DESC);

-- Brand response
CREATE TABLE review_response (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    review_id       UUID NOT NULL REFERENCES review(id),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    responder_id    UUID,
    body            TEXT NOT NULL,
    ai_drafted      BOOLEAN DEFAULT FALSE,
    ai_draft_meta   JSONB DEFAULT '{}'::jsonb,     -- Model used, draft version, etc.
    status          VARCHAR(20) DEFAULT 'published',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Helpfulness votes
CREATE TABLE review_vote (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    review_id       UUID NOT NULL REFERENCES review(id),
    voter_fingerprint VARCHAR(255) NOT NULL,
    vote_type       VARCHAR(10) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (review_id, voter_fingerprint)
);

-- Q&A
CREATE TABLE question (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    product_id      UUID NOT NULL REFERENCES product(id),
    asker_id        UUID REFERENCES reviewer(id),
    body            TEXT NOT NULL,
    status          VARCHAR(20) DEFAULT 'pending',
    ai_analysis     JSONB DEFAULT '{}'::jsonb,     -- Auto-answer candidates, similar questions
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE answer (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    question_id     UUID NOT NULL REFERENCES question(id),
    answerer_id     UUID REFERENCES reviewer(id),
    tenant_id       UUID REFERENCES tenant(id),
    body            TEXT NOT NULL,
    is_brand_answer BOOLEAN DEFAULT FALSE,
    ai_generated    BOOLEAN DEFAULT FALSE,
    status          VARCHAR(20) DEFAULT 'pending',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Materialised aggregate ratings (refreshed by trigger or background job)
CREATE MATERIALIZED VIEW product_rating_summary AS
SELECT
    r.product_id,
    r.tenant_id,
    COUNT(*) AS total_reviews,
    ROUND(AVG(r.rating)::numeric, 2) AS average_rating,
    COUNT(*) FILTER (WHERE r.rating = 1) AS rating_1,
    COUNT(*) FILTER (WHERE r.rating = 2) AS rating_2,
    COUNT(*) FILTER (WHERE r.rating = 3) AS rating_3,
    COUNT(*) FILTER (WHERE r.rating = 4) AS rating_4,
    COUNT(*) FILTER (WHERE r.rating = 5) AS rating_5,
    -- Aggregate attribute averages from JSONB
    jsonb_object_agg(
        attr.name,
        ROUND(AVG(attr.score)::numeric, 2)
    ) FILTER (WHERE attr.name IS NOT NULL) AS attribute_averages
FROM review r
LEFT JOIN LATERAL jsonb_to_recordset(r.attributes) AS attr(name text, score numeric)
    ON TRUE
WHERE r.status = 'approved'
GROUP BY r.product_id, r.tenant_id;

CREATE UNIQUE INDEX idx_rating_summary_product ON product_rating_summary(product_id);

-- Syndication
CREATE TABLE syndication_partner (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    config          JSONB NOT NULL,                -- Feed format, endpoint, field mappings
    status          VARCHAR(20) DEFAULT 'active',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE syndication_entry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    partner_id      UUID NOT NULL REFERENCES syndication_partner(id),
    review_id       UUID NOT NULL REFERENCES review(id),
    product_gtin    VARCHAR(14) NOT NULL,
    status          VARCHAR(20) DEFAULT 'pending',
    partner_metadata JSONB DEFAULT '{}'::jsonb,    -- Partner-specific response data
    syndicated_at   TIMESTAMPTZ,
    UNIQUE (partner_id, review_id)
);
```

### Example Queries Showing the Hybrid Advantage

```sql
-- PDP: Get reviews with pre-joined data (no multi-table JOIN for attributes)
SELECT id, rating, title, body, attributes, ai_analysis->>'sentiment' AS sentiment,
       verified_purchase, helpful_count, published_at
FROM review
WHERE product_id = $1 AND status = 'approved'
ORDER BY published_at DESC
LIMIT 20;

-- Filter by attribute score within JSONB
SELECT id, rating, title, body
FROM review
WHERE product_id = $1
  AND status = 'approved'
  AND attributes @> '[{"name": "fit", "label": "Runs small"}]'::jsonb;

-- Sentiment trend query using JSONB extraction
SELECT DATE_TRUNC('week', created_at) AS week,
       ai_analysis->>'sentiment' AS sentiment,
       COUNT(*) AS count
FROM review
WHERE product_id = $1 AND ai_analysis ? 'sentiment'
GROUP BY week, sentiment
ORDER BY week;

-- Theme frequency across a tenant's reviews
SELECT theme, COUNT(*) AS frequency
FROM review,
     jsonb_array_elements_text(ai_analysis->'themes') AS theme
WHERE tenant_id = $1 AND status = 'approved'
GROUP BY theme
ORDER BY frequency DESC
LIMIT 20;
```

---

## Pros

- **Best of both worlds**: Core fields (rating, status, product_id, verified_purchase) have proper columns with indexes, constraints, and efficient aggregation. Flexible fields (attributes, AI outputs, tenant settings) use JSONB without schema migrations.
- **Category-specific attributes without schema changes**: Apparel can have "fit" and "fabric_quality"; electronics can have "battery_life" and "build_quality" — all stored in the same attributes JSONB column, with the rubric defined per tenant/category in the attribute_rubric table.
- **AI analysis evolves freely**: As AI models change (new sentiment categories, new theme taxonomies, new classification labels), the ai_analysis JSONB column absorbs new fields without ALTER TABLE. Old reviews retain their original analysis; new reviews get enhanced analysis.
- **Single database, single deployment**: No need for a separate document store or event bus. PostgreSQL handles everything, reducing operational complexity dramatically compared to polyglot persistence.
- **JSONB is queryable and indexable**: PostgreSQL GIN indexes on JSONB support efficient containment queries (@>), existence checks (?), and path-based extraction (->>'key'). This is not a black-box blob — it is a queryable document within a relational context.
- **Simpler API surface**: The review API can accept and return a single JSON object with nested attributes and AI analysis, mapping directly to the JSONB columns without ORM impedance mismatch.
- **FTC/compliance preserved**: Moderation decisions, consent records, and verified purchase flags remain in relational columns with proper constraints. The compliance-critical path is fully relational; only the variable metadata is JSONB.

## Cons

- **JSONB query performance at scale**: While GIN-indexed JSONB queries are fast for containment checks, complex aggregations across JSONB fields (e.g., average attribute scores across millions of reviews) are slower than equivalent columnar queries. The materialised view mitigates this but adds refresh overhead.
- **Schema validation is application-side**: Unlike relational columns with CHECK constraints and NOT NULL, JSONB columns accept any shape. Validation must be enforced in the application layer or via JSON Schema checks in triggers, which is more error-prone.
- **Mixed query patterns**: Developers must know which fields are columns (use WHERE clause) and which are JSONB (use -> / ->> operators). This creates a steeper learning curve and potential for inefficient queries when developers use JSONB operators on data that should be a column.
- **Reporting complexity**: Business intelligence tools and SQL-based reporting are less comfortable with JSONB extraction than with flat columns. Analytical queries may need CTEs or LATERAL joins to unnest JSONB arrays, adding query complexity.
- **Migration from JSONB to column**: If a JSONB field proves to be queried so heavily that it should be a proper column (e.g., sentiment becomes a core filter), migrating it out requires a backfill migration and application code changes.
- **Storage overhead**: JSONB has more storage overhead per value than native column types (each key name is stored per row). For millions of reviews with identical JSONB key structures, this adds up compared to normalised columns.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Database | PostgreSQL 16+ (JSONB, GIN indexes, generated columns, RLS) |
| ORM | Prisma (native JSONB support in TypeScript) or Drizzle ORM |
| Validation | Zod or AJV for JSON Schema validation of JSONB payloads at the API layer |
| Migrations | Prisma Migrate or golang-migrate |
| Search | PostgreSQL tsvector for review text; consider Typesense or Meilisearch for faceted search across attributes |
| Caching | Redis for materialised view snapshots and PDP widget data |
| Background jobs | BullMQ (Node.js) for AI pipeline orchestration and materialised view refresh |
| Object storage | S3-compatible for media files |
| Analytics | DuckDB or ClickHouse for analytical queries on exported review data (if PostgreSQL JSONB aggregations become too slow) |

---

## Migration and Scaling Considerations

- **JSONB to column promotion**: Establish a monitoring pattern: if a JSONB field is queried in more than 30% of read queries, promote it to a proper column. Use generated columns (e.g., `sentiment VARCHAR GENERATED ALWAYS AS (ai_analysis->>'sentiment') STORED`) as a zero-downtime intermediate step.
- **Materialised view refresh strategy**: Use `REFRESH MATERIALIZED VIEW CONCURRENTLY` (requires a unique index) triggered by a background job after review batch processing, not on every insert. During peak traffic, reduce refresh frequency.
- **Partitioning**: Partition the review table by tenant_id (hash partitioning) for large multi-tenant deployments. This improves query performance and enables tenant-level maintenance operations.
- **Read replicas**: Route PDP widget queries to read replicas. The JSONB columns travel with the replication stream — no special handling needed.
- **JSONB compression**: PostgreSQL TOAST automatically compresses large JSONB values. For very large AI analysis payloads, consider storing detailed model outputs in a separate ai_analysis_detail table and keeping only summary fields in the review JSONB.
- **Export compatibility**: JSONB fields export naturally to JSON files for data portability. For CSV export, flatten JSONB at export time using jsonb_each or jsonb_to_recordset.
- **Schema evolution**: New JSONB fields are additive — old rows simply lack the key, which application code handles with optional chaining. No migration needed for new fields. Removed fields stay in old rows harmlessly.
