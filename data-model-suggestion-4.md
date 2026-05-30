# Data Model Suggestion 4: Relational Core + Knowledge Graph for AI and Syndication

> Project: 409 — Product Reviews & UGC Platform
> Approach: PostgreSQL for transactional CRUD + Neo4j knowledge graph for AI analysis, syndication matching, and relationship-driven queries

---

## Summary

A polyglot persistence architecture that pairs a PostgreSQL relational database for the transactional core (review CRUD, moderation workflows, consent management, multi-tenant isolation) with a Neo4j knowledge graph that models the rich relationships between products, reviews, reviewers, themes, sentiments, and retail partners. The knowledge graph excels at the specific query patterns that differentiate an AI-native reviews platform from a basic CRUD application: "Which products share negative sentiment about durability?", "Which reviewers consistently provide high-quality, verified reviews across product categories?", "Which themes are trending across a brand's entire portfolio this quarter?", and "Map all reviews for GTIN X across all syndication partners." These traversal-heavy, relationship-centric queries are natural in a graph model but require complex multi-join SQL or pre-computed materialised views in a purely relational system.

This approach is the specialty option for this domain because a reviews and UGC platform is fundamentally a relationship-rich system: reviews connect products to people through sentiment, themes connect across product categories, syndication maps products to retail partners through identifiers, and AI analysis creates derived relationships (similarity, topic clustering, fake-review networks) that are first-class citizens in a graph but afterthoughts in a relational model.

---

## Key Entities and Relationships

### Graph Model (Neo4j)

```
Node Labels:
  (:Tenant)         — Brand/merchant account
  (:Product)        — Product with identifiers
  (:Review)         — Individual review
  (:Reviewer)       — Person who wrote the review
  (:Theme)          — Extracted topic/theme (e.g., "durability", "sizing")
  (:Sentiment)      — Sentiment category node
  (:MediaAsset)     — Photo/video UGC
  (:MediaTag)       — AI-detected tag on media
  (:Category)       — Product category
  (:Identifier)     — GTIN/UPC/MPN node
  (:RetailPartner)  — Syndication partner
  (:Question)       — Product Q&A question
  (:Answer)         — Q&A answer
  (:ModerationEvent)— Moderation decision node

Relationships:
  (Tenant)-[:OWNS]->(Product)
  (Product)-[:IN_CATEGORY]->(Category)
  (Product)-[:IDENTIFIED_BY]->(Identifier)       -- GTIN/UPC edges
  (Review)-[:REVIEWS]->(Product)
  (Review)-[:WRITTEN_BY]->(Reviewer)
  (Review)-[:BELONGS_TO]->(Tenant)
  (Review)-[:HAS_SENTIMENT {score: 0.87}]->(Sentiment)
  (Review)-[:MENTIONS_THEME {weight: 0.9}]->(Theme)
  (Review)-[:INCLUDES]->(MediaAsset)
  (MediaAsset)-[:TAGGED_AS {confidence: 0.95}]->(MediaTag)
  (Review)-[:MODERATED_BY]->(ModerationEvent)
  (Review)-[:SYNDICATED_TO {status: 'accepted'}]->(RetailPartner)
  (Reviewer)-[:ALSO_REVIEWED]->(Product)          -- Derived relationship
  (Product)-[:SIMILAR_SENTIMENT {theme: 'durability'}]->(Product)  -- AI-derived
  (Question)-[:ABOUT]->(Product)
  (Answer)-[:ANSWERS]->(Question)
  (Reviewer)-[:ASKED]->(Question)
  (Reviewer)-[:ANSWERED]->(Answer)
  (RetailPartner)-[:ACCEPTS_IDENTIFIER_TYPE]->(IdentifierType)
  (Product)-[:MATCHED_AT {gtin: '0123456789012'}]->(RetailPartner)
```

### Graph Schema Examples (Cypher)

```cypher
// Create product with identifiers
CREATE (p:Product {
  id: $productId,
  tenantId: $tenantId,
  title: 'Trail Runner Pro',
  externalId: 'shopify-1234'
})
CREATE (g:Identifier {type: 'gtin', value: '0012345678901'})
CREATE (u:Identifier {type: 'upc', value: '012345678901'})
CREATE (p)-[:IDENTIFIED_BY]->(g)
CREATE (p)-[:IDENTIFIED_BY]->(u)

// Create review with theme and sentiment relationships
CREATE (r:Review {
  id: $reviewId,
  rating: 4,
  title: 'Great for daily runs',
  body: 'Comfortable shoe, good cushioning, sole wore down after 3 months.',
  verifiedPurchase: true,
  incentivised: false,
  locale: 'en-US',
  status: 'approved',
  publishedAt: datetime()
})
CREATE (r)-[:REVIEWS]->(p)
CREATE (r)-[:WRITTEN_BY]->(reviewer)
CREATE (r)-[:HAS_SENTIMENT {score: 0.72}]->(:Sentiment {label: 'mixed'})
CREATE (r)-[:MENTIONS_THEME {weight: 0.95, sentiment: 'positive'}]->(:Theme {name: 'comfort'})
CREATE (r)-[:MENTIONS_THEME {weight: 0.88, sentiment: 'negative'}]->(:Theme {name: 'durability'})

// Moderation as a graph event
CREATE (m:ModerationEvent {
  id: $moderationId,
  decision: 'approve',
  source: 'ai_auto',
  model: 'moderation-v3.1',
  confidence: 0.97,
  reasons: [],
  timestamp: datetime()
})
CREATE (r)-[:MODERATED_BY]->(m)
```

### Graph Queries That Demonstrate the Advantage

```cypher
// 1. Theme trend analysis across all products for a tenant
//    "What themes are customers talking about most this quarter?"
MATCH (t:Tenant {id: $tenantId})<-[:BELONGS_TO]-(r:Review)-[:MENTIONS_THEME]->(theme:Theme)
WHERE r.publishedAt > datetime() - duration('P90D')
  AND r.status = 'approved'
RETURN theme.name AS theme,
       COUNT(r) AS mentions,
       AVG(r.rating) AS avg_rating,
       COLLECT(DISTINCT r.id)[..5] AS sample_reviews
ORDER BY mentions DESC
LIMIT 20

// 2. Syndication matching: Find all reviews for a product across all partners
//    "Which retail partners carry this product and what reviews are syndicated?"
MATCH (p:Product {id: $productId})-[:IDENTIFIED_BY]->(ident:Identifier)
MATCH (partner:RetailPartner)-[:ACCEPTS_IDENTIFIER_TYPE]->(it)
WHERE it.type = ident.type
OPTIONAL MATCH (r:Review)-[:REVIEWS]->(p)
WHERE r.status = 'approved'
OPTIONAL MATCH (r)-[syn:SYNDICATED_TO]->(partner)
RETURN partner.name,
       ident.value AS matched_identifier,
       COUNT(r) AS eligible_reviews,
       COUNT(syn) AS syndicated_reviews,
       COLLECT(DISTINCT syn.status) AS statuses

// 3. Reviewer quality scoring: Find consistent, high-quality reviewers
//    "Which reviewers write verified, detailed reviews across multiple categories?"
MATCH (reviewer:Reviewer)-[:WROTE]->(r:Review)-[:REVIEWS]->(p:Product)-[:IN_CATEGORY]->(c:Category)
WHERE r.verifiedPurchase = true
  AND r.status = 'approved'
  AND size(r.body) > 100
WITH reviewer, COUNT(DISTINCT c) AS categories_reviewed, COUNT(r) AS total_reviews,
     AVG(r.rating) AS avg_rating
WHERE categories_reviewed >= 3 AND total_reviews >= 5
RETURN reviewer.displayName, categories_reviewed, total_reviews, avg_rating
ORDER BY total_reviews DESC

// 4. Fake review detection: Find suspicious review clusters
//    "Show me reviewers who reviewed the same products within short time windows"
MATCH (r1:Review)-[:WRITTEN_BY]->(rev1:Reviewer),
      (r2:Review)-[:WRITTEN_BY]->(rev2:Reviewer)
WHERE r1.id <> r2.id
  AND r1.rating = 5 AND r2.rating = 5
  AND (r1)-[:REVIEWS]->()<-[:REVIEWS]-(r2)
  AND abs(duration.between(r1.createdAt, r2.createdAt).minutes) < 60
  AND rev1.id <> rev2.id
RETURN rev1.id, rev2.id, COUNT(*) AS overlapping_reviews
ORDER BY overlapping_reviews DESC

// 5. Product similarity by shared sentiment themes
//    "What other products have similar customer sentiment about comfort?"
MATCH (p:Product {id: $productId})<-[:REVIEWS]-(r:Review)-[:MENTIONS_THEME]->(theme:Theme {name: 'comfort'})
WITH p, theme, AVG(r.rating) AS source_comfort_rating
MATCH (other:Product)<-[:REVIEWS]-(r2:Review)-[:MENTIONS_THEME]->(theme)
WHERE other.id <> p.id AND r2.status = 'approved'
WITH other, AVG(r2.rating) AS comfort_rating, COUNT(r2) AS review_count, source_comfort_rating
WHERE ABS(comfort_rating - source_comfort_rating) < 0.5
RETURN other.title, comfort_rating, review_count
ORDER BY review_count DESC
LIMIT 10

// 6. Impact analysis: "If we improve durability, which products benefit most?"
MATCH (r:Review)-[mt:MENTIONS_THEME]->(t:Theme {name: 'durability'})
WHERE mt.sentiment = 'negative'
MATCH (r)-[:REVIEWS]->(p:Product)
WITH p, COUNT(r) AS negative_durability_mentions, AVG(r.rating) AS avg_rating
RETURN p.title, negative_durability_mentions, avg_rating
ORDER BY negative_durability_mentions DESC
LIMIT 20
```

### PostgreSQL Relational Core (Transactional)

The PostgreSQL side handles CRUD operations, multi-tenant isolation, consent management, and the transactional write path. It uses a simplified version of Suggestion 3's hybrid schema.

```sql
-- PostgreSQL handles the transactional core
CREATE TABLE tenant (
    id          UUID PRIMARY KEY,
    name        VARCHAR(255) NOT NULL,
    slug        VARCHAR(100) UNIQUE NOT NULL,
    settings    JSONB DEFAULT '{}',
    created_at  TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE product (
    id          UUID PRIMARY KEY,
    tenant_id   UUID NOT NULL REFERENCES tenant(id),
    external_id VARCHAR(255) NOT NULL,
    title       VARCHAR(500) NOT NULL,
    gtin        VARCHAR(14),
    upc         VARCHAR(12),
    category    VARCHAR(255),
    status      VARCHAR(20) DEFAULT 'active',
    created_at  TIMESTAMPTZ DEFAULT now(),
    UNIQUE (tenant_id, external_id)
);

CREATE TABLE reviewer (
    id          UUID PRIMARY KEY,
    tenant_id   UUID NOT NULL REFERENCES tenant(id),
    email       VARCHAR(255),
    display_name VARCHAR(100),
    consent     JSONB DEFAULT '{}',
    created_at  TIMESTAMPTZ DEFAULT now(),
    UNIQUE (tenant_id, email)
);

CREATE TABLE review (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    product_id      UUID NOT NULL REFERENCES product(id),
    reviewer_id     UUID NOT NULL REFERENCES reviewer(id),
    rating          SMALLINT NOT NULL CHECK (rating BETWEEN 1 AND 5),
    title           VARCHAR(300),
    body            TEXT NOT NULL,
    verified_purchase BOOLEAN DEFAULT FALSE,
    incentivised    BOOLEAN DEFAULT FALSE,
    status          VARCHAR(20) DEFAULT 'pending',
    attributes      JSONB DEFAULT '[]',
    published_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT now(),
    -- Flag indicating whether this review has been synced to Neo4j
    graph_synced    BOOLEAN DEFAULT FALSE,
    graph_synced_at TIMESTAMPTZ
);

CREATE TABLE moderation_decision (
    id              UUID PRIMARY KEY,
    review_id       UUID NOT NULL REFERENCES review(id),
    decision        VARCHAR(20) NOT NULL,
    decision_source VARCHAR(20) NOT NULL,
    context         JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE consent_record (
    id              UUID PRIMARY KEY,
    reviewer_id     UUID NOT NULL REFERENCES reviewer(id),
    consent_type    VARCHAR(50) NOT NULL,
    granted         BOOLEAN NOT NULL,
    ip_address      INET,
    created_at      TIMESTAMPTZ DEFAULT now()
);

-- ... (review_media, review_response, question, answer tables
--      follow the same pattern as Suggestion 3)
```

### Synchronisation Between PostgreSQL and Neo4j

```
                    ┌──────────────┐
   API Request ───> │  PostgreSQL  │  (Write path: CRUD + compliance)
                    │  (primary)   │
                    └──────┬───────┘
                           │
                    Change Data Capture (CDC)
                    or Application-level events
                           │
                    ┌──────▼───────┐
                    │  Event Bus   │  (Kafka / NATS)
                    │              │
                    └──────┬───────┘
                           │
              ┌────────────┼────────────┐
              ▼                         ▼
    ┌─────────────────┐      ┌─────────────────┐
    │     Neo4j       │      │   Redis Cache    │
    │ (Knowledge Graph)│      │  (PDP widgets)  │
    │  AI queries,    │      │                  │
    │  syndication,   │      │                  │
    │  fraud detection│      │                  │
    └─────────────────┘      └─────────────────┘
```

---

## Pros

- **Natural representation of review ecosystems**: Reviews are fundamentally about relationships — a person rates a product, mentions themes, triggers moderation, gets syndicated to partners. A graph model represents these as first-class edges rather than foreign keys buried in join tables.
- **AI analysis as graph enrichment**: When AI extracts themes, sentiment, and photo tags, these become nodes and edges in the graph. New AI capabilities (e.g., detecting reviewer credibility networks, identifying review bombing campaigns) add new node/edge types without schema changes.
- **Syndication matching is a graph traversal**: Finding which reviews can be syndicated to which retail partners (by matching GTIN/UPC identifiers the partner accepts) is a natural graph query. The relational equivalent requires multi-way JOINs across product_identifier, syndication_partner, and mapping tables.
- **Fake review detection**: Identifying coordinated fake review networks (clusters of reviewers reviewing the same products in short time windows with identical ratings) is a classic graph pattern-matching problem. Neo4j's Cypher makes this a single query; SQL requires recursive CTEs or application-level logic.
- **Theme and sentiment analysis across the portfolio**: "Show me all products where customers mention 'battery life' negatively" traverses Review -> Theme edges with sentiment properties. Adding a new theme or sentiment category is just a new node — no schema migration.
- **Recommendation and similarity**: "Customers who liked this product also liked..." and "Products with similar sentiment profiles" are graph-native queries that enable future recommendation features.
- **Compliance stays relational**: The PostgreSQL core handles consent records, moderation audit trails, and verified-purchase enforcement with full ACID guarantees. The graph is an enrichment layer, not the system of record for compliance.

## Cons

- **Operational complexity of two databases**: Running PostgreSQL and Neo4j in production doubles the operational surface — two backup strategies, two monitoring systems, two failure modes, two scaling paths. This is the most significant cost of this approach.
- **Data synchronisation challenges**: Keeping PostgreSQL and Neo4j in sync requires a reliable CDC or event pipeline. If the sync fails, the graph becomes stale. Eventual consistency between the two stores must be handled gracefully.
- **Team expertise requirements**: Neo4j/Cypher is a specialised skill. The team needs developers comfortable with graph thinking, Cypher query optimisation, and Neo4j operational management. This is a narrower talent pool than PostgreSQL/SQL.
- **Write path latency**: Every review submission writes to PostgreSQL and then asynchronously to Neo4j. If the application needs the graph for the write path (e.g., real-time fake detection before publishing), this adds latency or requires synchronous dual-writes.
- **Cost**: Neo4j Aura (managed) or self-hosted Neo4j Enterprise has non-trivial licensing and infrastructure costs. For a self-hosted open-source platform, this may conflict with the goal of minimising operational costs.
- **Graph query performance at extreme scale**: Neo4j handles millions of nodes well, but traversals that touch large portions of the graph (e.g., portfolio-wide theme analysis across 100M reviews) require careful query tuning and may need pre-computed projections via the Graph Data Science library.
- **Duplication of data**: Product and review data exists in both PostgreSQL and Neo4j, with slightly different representations. This duplication increases storage costs and creates potential for drift if the sync pipeline has bugs.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Transactional DB | PostgreSQL 16+ (CRUD, compliance, multi-tenancy) |
| Knowledge graph | Neo4j 5.x (Community for self-hosted; Aura for managed) |
| Sync pipeline | Debezium CDC from PostgreSQL -> Kafka -> Neo4j Sink Connector |
| Event bus | Apache Kafka or Redpanda |
| Caching | Redis for PDP widget data and aggregate ratings |
| Graph analytics | Neo4j Graph Data Science library (community detection, node similarity, embeddings) |
| API layer | GraphQL (Strawberry/Ariadne for Python; Apollo for Node.js) unifying PostgreSQL + Neo4j reads |
| AI pipeline | Python services consuming Kafka events, writing enrichment back to both stores |
| Object storage | S3-compatible for media |
| Search | Typesense or Meilisearch for full-text review search with facets |

---

## Migration and Scaling Considerations

- **Incremental adoption**: Start with PostgreSQL only (Suggestion 1 or 3). Add Neo4j when the AI analysis features and syndication matching reach the point where relational queries become unwieldy. The CDC pipeline can bootstrap the graph from existing PostgreSQL data.
- **Graph-first features**: Use Neo4j for the features that justify it (theme analysis, syndication matching, fraud detection, reviewer quality scoring) and keep everything else in PostgreSQL. Do not try to replace PostgreSQL with Neo4j for CRUD operations.
- **Neo4j scaling**: Neo4j supports read replicas and sharding (via Neo4j Fabric). For multi-tenant workloads, consider tenant-based database separation in Neo4j Fabric if tenant data volumes diverge significantly.
- **Fallback strategy**: Design the application so that if Neo4j is unavailable, the platform continues to operate for review submission, moderation, and display (from PostgreSQL/Redis). Graph-dependent features (theme dashboards, fraud alerts, syndication matching) degrade gracefully.
- **CDC reliability**: Use Debezium with exactly-once semantics and dead-letter queues. Monitor the sync lag between PostgreSQL commit and Neo4j write as a key operational metric.
- **Graph Data Science for batch analytics**: Use the Neo4j GDS library for batch operations: community detection (find reviewer clusters), node similarity (find similar products), and graph embeddings (vector representations for ML models). Run these as scheduled jobs, not real-time queries.
- **Cost optimisation**: Neo4j Community Edition is free and supports the core graph features. Reserve Enterprise/Aura for production workloads that need clustering, role-based access, and managed backups. For development and self-hosted small deployments, Community Edition is sufficient.
- **Export and portability**: Neo4j data can be exported as CSV or JSON via APOC procedures. For the data portability promise, the PostgreSQL side is the canonical export source; Neo4j is a derived, enrichment layer.
