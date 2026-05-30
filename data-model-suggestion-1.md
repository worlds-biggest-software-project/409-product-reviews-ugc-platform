# Data Model Suggestion 1: Normalized Relational (PostgreSQL)

> Project: 409 — Product Reviews & UGC Platform
> Approach: Fully normalized relational schema with PostgreSQL

---

## Summary

A traditional normalized relational database design using PostgreSQL, where every entity has its own table with well-defined foreign key relationships, strict data integrity constraints, and normalized structure through at least 3NF. This approach prioritises data consistency, referential integrity, and mature tooling — making it the most predictable and well-understood option for a platform that handles verified purchases, FTC audit trails, and multi-tenant syndication.

---

## Key Entities and Relationships

### Entity Relationship Overview

```
Tenant (1) ──< Product (1) ──< Review (1) ──< ReviewMedia
                  │                │                 
                  │                ├──< ReviewAttribute
                  │                │
                  │                ├──< ModerationDecision
                  │                │
                  │                ├──< ReviewResponse (brand reply)
                  │                │
                  │                └──< ReviewVote (helpful/unhelpful)
                  │
                  ├──< Question (1) ──< Answer
                  │
                  └──< ProductIdentifier (GTIN/UPC/MPN)

Reviewer (1) ──< Review
             ──< Question
             ──< Answer

ReviewRequest (1) ──< Review (via token linkage)

SyndicationFeed ──< SyndicationEntry ──< Review

AIAnalysisJob (1) ──< SentimentResult
                  ──< ThemeExtraction
                  ──< ReviewSummary
```

### Core Schema

```sql
-- Multi-tenant isolation
CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) UNIQUE NOT NULL,
    settings        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Product catalog (synced from commerce platform)
CREATE TABLE product (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    external_id     VARCHAR(255) NOT NULL,       -- Commerce platform ID
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    category        VARCHAR(255),
    image_url       TEXT,
    status          VARCHAR(20) DEFAULT 'active',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, external_id)
);

-- Standard product identifiers for syndication matching
CREATE TABLE product_identifier (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id      UUID NOT NULL REFERENCES product(id) ON DELETE CASCADE,
    identifier_type VARCHAR(20) NOT NULL,         -- 'gtin', 'upc', 'ean', 'mpn', 'sku'
    identifier_value VARCHAR(50) NOT NULL,
    UNIQUE (identifier_type, identifier_value)
);
CREATE INDEX idx_product_identifier_value ON product_identifier(identifier_value);

-- Reviewer identity (may or may not have an account)
CREATE TABLE reviewer (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           VARCHAR(255),
    display_name    VARCHAR(100),
    external_id     VARCHAR(255),                 -- Commerce platform customer ID
    verified        BOOLEAN DEFAULT FALSE,
    gdpr_consent    BOOLEAN DEFAULT FALSE,
    consent_date    TIMESTAMPTZ,
    locale          VARCHAR(10),                  -- ISO 639-1 + ISO 3166-1 (e.g. 'en-US')
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, email)
);

-- Post-purchase review request tracking
CREATE TABLE review_request (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    reviewer_id     UUID NOT NULL REFERENCES reviewer(id),
    product_id      UUID NOT NULL REFERENCES product(id),
    order_id        VARCHAR(255) NOT NULL,
    order_date      TIMESTAMPTZ NOT NULL,
    channel         VARCHAR(20) NOT NULL,          -- 'email', 'sms'
    token           VARCHAR(255) UNIQUE NOT NULL,  -- JWT or unique token
    sent_at         TIMESTAMPTZ,
    opened_at       TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    status          VARCHAR(20) DEFAULT 'pending', -- pending, sent, opened, completed, expired
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Core review entity
CREATE TABLE review (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    product_id      UUID NOT NULL REFERENCES product(id),
    reviewer_id     UUID NOT NULL REFERENCES reviewer(id),
    request_id      UUID REFERENCES review_request(id),
    rating          SMALLINT NOT NULL CHECK (rating BETWEEN 1 AND 5),
    title           VARCHAR(300),
    body            TEXT NOT NULL,
    locale          VARCHAR(10),
    verified_purchase BOOLEAN DEFAULT FALSE,
    incentivised    BOOLEAN DEFAULT FALSE,         -- FTC disclosure
    incentive_type  VARCHAR(50),                   -- 'discount', 'free_product', 'points'
    status          VARCHAR(20) DEFAULT 'pending', -- pending, approved, rejected, flagged
    published_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_review_product ON review(product_id, status, created_at DESC);
CREATE INDEX idx_review_tenant_status ON review(tenant_id, status);
CREATE INDEX idx_review_rating ON review(product_id, rating);

-- Attribute scores (fit, quality, value, etc.)
CREATE TABLE review_attribute (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    review_id       UUID NOT NULL REFERENCES review(id) ON DELETE CASCADE,
    attribute_name  VARCHAR(100) NOT NULL,         -- 'fit', 'quality', 'value', 'ease_of_use'
    score           SMALLINT NOT NULL CHECK (score BETWEEN 1 AND 5),
    label           VARCHAR(50)                    -- 'runs_small', 'true_to_size', 'runs_large'
);

-- Photo/video UGC attached to reviews
CREATE TABLE review_media (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    review_id       UUID NOT NULL REFERENCES review(id) ON DELETE CASCADE,
    media_type      VARCHAR(10) NOT NULL,          -- 'photo', 'video'
    storage_url     TEXT NOT NULL,
    thumbnail_url   TEXT,
    mime_type       VARCHAR(50),
    file_size_bytes BIGINT,
    ai_tags         TEXT[],                        -- ['lifestyle', 'unboxing', 'defect']
    moderation_status VARCHAR(20) DEFAULT 'pending',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Moderation audit trail (FTC/compliance critical)
CREATE TABLE moderation_decision (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    review_id       UUID NOT NULL REFERENCES review(id),
    decision        VARCHAR(20) NOT NULL,          -- 'approve', 'reject', 'flag', 'escalate'
    decision_source VARCHAR(20) NOT NULL,          -- 'ai_auto', 'human', 'rule'
    model_name      VARCHAR(100),                  -- AI model identifier
    model_version   VARCHAR(50),
    confidence      DECIMAL(5,4),
    reasons         TEXT[],                        -- ['spam', 'toxicity', 'fake_review']
    moderator_id    UUID,                          -- Human moderator if applicable
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_moderation_review ON moderation_decision(review_id, created_at DESC);

-- Brand responses to reviews
CREATE TABLE review_response (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    review_id       UUID NOT NULL REFERENCES review(id),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    responder_id    UUID,                          -- Admin/brand user
    body            TEXT NOT NULL,
    ai_drafted      BOOLEAN DEFAULT FALSE,
    status          VARCHAR(20) DEFAULT 'published',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Helpfulness votes
CREATE TABLE review_vote (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    review_id       UUID NOT NULL REFERENCES review(id),
    voter_fingerprint VARCHAR(255) NOT NULL,       -- Hashed IP or session
    vote_type       VARCHAR(10) NOT NULL,          -- 'helpful', 'unhelpful'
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
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE answer (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    question_id     UUID NOT NULL REFERENCES question(id),
    answerer_id     UUID REFERENCES reviewer(id),
    tenant_id       UUID REFERENCES tenant(id),    -- Non-null = brand answer
    body            TEXT NOT NULL,
    is_brand_answer BOOLEAN DEFAULT FALSE,
    status          VARCHAR(20) DEFAULT 'pending',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Aggregate rating cache (materialised for PDP performance)
CREATE TABLE product_rating_summary (
    product_id      UUID PRIMARY KEY REFERENCES product(id),
    total_reviews   INTEGER DEFAULT 0,
    average_rating  DECIMAL(3,2) DEFAULT 0.00,
    rating_1_count  INTEGER DEFAULT 0,
    rating_2_count  INTEGER DEFAULT 0,
    rating_3_count  INTEGER DEFAULT 0,
    rating_4_count  INTEGER DEFAULT 0,
    rating_5_count  INTEGER DEFAULT 0,
    total_questions INTEGER DEFAULT 0,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- AI analysis outputs
CREATE TABLE ai_review_summary (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id      UUID NOT NULL REFERENCES product(id),
    summary_text    TEXT NOT NULL,
    highlights      TEXT[],                        -- Top positive themes
    lowlights       TEXT[],                        -- Top negative themes
    model_name      VARCHAR(100),
    model_version   VARCHAR(50),
    review_count    INTEGER,                       -- Number of reviews summarised
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ai_sentiment_result (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    review_id       UUID NOT NULL REFERENCES review(id),
    sentiment       VARCHAR(20) NOT NULL,          -- 'positive', 'negative', 'neutral', 'mixed'
    sentiment_score DECIMAL(5,4),
    themes          TEXT[],                        -- ['durability', 'sizing', 'packaging']
    model_name      VARCHAR(100),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Syndication
CREATE TABLE syndication_partner (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    feed_format     VARCHAR(20) NOT NULL,          -- 'xml', 'json', 'api'
    endpoint_url    TEXT,
    credentials     BYTEA,                         -- Encrypted
    status          VARCHAR(20) DEFAULT 'active',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE syndication_entry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    partner_id      UUID NOT NULL REFERENCES syndication_partner(id),
    review_id       UUID NOT NULL REFERENCES review(id),
    product_identifier VARCHAR(50) NOT NULL,       -- GTIN used for matching
    syndicated_at   TIMESTAMPTZ,
    status          VARCHAR(20) DEFAULT 'pending', -- pending, sent, accepted, rejected
    remote_id       VARCHAR(255),                  -- Partner's review ID
    UNIQUE (partner_id, review_id)
);

-- Consent and compliance
CREATE TABLE consent_record (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    reviewer_id     UUID NOT NULL REFERENCES reviewer(id),
    consent_type    VARCHAR(50) NOT NULL,           -- 'review_publication', 'email_marketing', 'data_processing'
    granted         BOOLEAN NOT NULL,
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Pros

- **Strong referential integrity**: Foreign keys enforce valid relationships across all entities — reviews always reference valid products, reviewers, and tenants, preventing orphaned or inconsistent data.
- **Mature tooling**: PostgreSQL has decades of production hardening, extensive ORM support (SQLAlchemy, Prisma, TypeORM, Diesel), and the broadest hosting availability of any relational database.
- **FTC/GDPR audit trail**: The moderation_decision and consent_record tables provide an immutable, queryable audit trail with full provenance — critical for FTC fake-review rule compliance and GDPR right-to-erasure requests.
- **Efficient aggregate queries**: The product_rating_summary table provides O(1) reads for PDP display, while the normalised review table supports complex analytical queries (rating distributions by date range, attribute correlations, sentiment trends).
- **Multi-tenant isolation**: Row-level security (RLS) in PostgreSQL can enforce tenant isolation without schema-per-tenant overhead, using tenant_id on every table.
- **Syndication clarity**: The product_identifier table with GTIN/UPC/MPN supports the industry-standard approach to review syndication matching, with unique constraints preventing duplicate identifiers.

## Cons

- **Schema rigidity**: Adding new attribute types, new media categories, or tenant-specific custom fields requires ALTER TABLE migrations, which can be disruptive at scale.
- **Category-specific attributes are awkward**: Different product categories need different attribute rubrics (apparel needs "fit", electronics needs "battery_life"). A normalised approach requires either a generic attribute table (as shown) or multiple category-specific tables, neither of which is elegant.
- **Write amplification under load**: High-volume review ingestion (e.g., Black Friday spikes) with multiple related inserts (review + attributes + media + moderation_decision) across many tables creates write contention that requires careful connection pooling and batching.
- **Aggregate maintenance**: The product_rating_summary table must be updated on every review insert/update/delete, creating a hot row per product. Triggers or application-level logic add complexity.
- **Join-heavy read paths**: Fetching a complete review with attributes, media, moderation history, responses, and votes requires 5+ JOINs, which becomes costly at scale without careful query optimisation and denormalisation.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Database | PostgreSQL 16+ with RLS for multi-tenancy |
| Connection pooling | PgBouncer or Supabase Supavisor |
| ORM / Query builder | Prisma (TypeScript) or SQLAlchemy (Python) |
| Migrations | Flyway or prisma migrate |
| Full-text search | PostgreSQL tsvector + GIN indexes for review body search |
| Caching | Redis for product_rating_summary and hot review lists |
| Object storage | S3-compatible (MinIO for self-hosted) for review media |
| Background jobs | BullMQ or Celery for AI analysis pipelines and syndication |

---

## Migration and Scaling Considerations

- **Horizontal read scaling**: Use PostgreSQL read replicas for PDP widget queries (which are read-heavy); write to primary for review submissions.
- **Partitioning**: Partition the review table by tenant_id (hash) or created_at (range) once row counts exceed 100M. Moderation_decision and ai_sentiment_result are candidates for time-based partitioning.
- **Sharding path**: If a single PostgreSQL instance becomes insufficient, Citus (distributed PostgreSQL) can distribute tables by tenant_id, maintaining SQL compatibility while distributing load.
- **Schema evolution**: Use versioned migrations with zero-downtime patterns (add column nullable, backfill, add constraint) to evolve the schema without service interruption.
- **Data retention**: Implement time-based archival for moderation_decision and consent_record (move to cold storage after regulatory retention period), keeping the active dataset lean.
- **Export and portability**: The normalised schema maps cleanly to CSV/JSON export for data portability — a key platform promise. Schema.org Review/AggregateRating JSON-LD can be generated directly from SQL queries.
