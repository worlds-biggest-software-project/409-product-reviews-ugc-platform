# Data Model Suggestion 2: Event-Sourced / CQRS Approach

> Project: 409 — Product Reviews & UGC Platform
> Approach: Event sourcing with Command Query Responsibility Segregation (CQRS)

---

## Summary

An event-sourced architecture where every state change is captured as an immutable event in an append-only log, with separate read models (projections) optimised for different query patterns. The write side appends events to streams (one per review, per product, per reviewer); the read side projects those events into purpose-built materialised views for PDP display, admin dashboards, syndication feeds, and AI analysis pipelines. This approach is particularly compelling for a reviews platform because the FTC and GDPR compliance requirements demand a complete, tamper-proof history of every moderation decision, consent change, and content modification — which event sourcing provides by design rather than as a bolt-on audit table.

---

## Key Entities and Relationships

### Event Stream Model

```
Streams (append-only):
  review-{reviewId}        → ReviewSubmitted, ReviewEdited, ReviewModerated, 
                              ReviewPublished, ReviewRejected, ReviewDeleted,
                              MediaAttached, MediaModerated,
                              AttributeScored, VoteRecorded
  
  product-{productId}      → ProductRegistered, ProductUpdated, 
                              IdentifierAdded, RatingSummaryRecalculated
  
  reviewer-{reviewerId}    → ReviewerRegistered, ConsentGranted, ConsentRevoked,
                              GDPRDeletionRequested, ProfileUpdated
  
  moderation-{reviewId}    → AIAnalysisStarted, AIAnalysisCompleted,
                              HumanReviewAssigned, HumanDecisionRecorded,
                              DecisionAppealed, DecisionOverridden
  
  syndication-{partnerId}  → FeedGenerated, ReviewSyndicated, 
                              SyndicationAccepted, SyndicationRejected
  
  qa-{questionId}          → QuestionAsked, AnswerPosted, AnswerAccepted,
                              QuestionModerated
  
  request-{requestId}      → RequestCreated, EmailSent, SMSSent,
                              RequestOpened, RequestCompleted, RequestExpired
```

### Event Schema Examples

```typescript
// Base event envelope (CloudEvents 1.0 compatible)
interface DomainEvent {
  id: string;                    // UUID
  type: string;                  // e.g., "review.submitted"
  source: string;                // e.g., "/tenants/{tenantId}/reviews"
  subject: string;               // Stream ID (e.g., "review-abc123")
  time: string;                  // ISO 8601
  datacontenttype: string;       // "application/json"
  specversion: string;           // "1.0"
  data: Record<string, unknown>;
  metadata: {
    tenantId: string;
    causationId: string;         // ID of the command that caused this event
    correlationId: string;       // Traces across multiple events
    userId?: string;
    version: number;             // Stream version for optimistic concurrency
  };
}

// Review lifecycle events
interface ReviewSubmitted {
  type: "review.submitted";
  data: {
    reviewId: string;
    productId: string;
    reviewerId: string;
    requestId?: string;
    rating: number;              // 1-5
    title?: string;
    body: string;
    locale: string;
    verifiedPurchase: boolean;
    incentivised: boolean;
    incentiveType?: string;
    attributes: Array<{
      name: string;
      score: number;
      label?: string;
    }>;
    media: Array<{
      mediaId: string;
      mediaType: "photo" | "video";
      storageUrl: string;
    }>;
    consent: {
      publicationConsent: boolean;
      dataProcessingConsent: boolean;
      ipAddress: string;
      userAgent: string;
    };
  };
}

interface ReviewModerated {
  type: "review.moderated";
  data: {
    reviewId: string;
    decision: "approve" | "reject" | "flag" | "escalate";
    source: "ai_auto" | "human" | "rule";
    modelName?: string;
    modelVersion?: string;
    confidence?: number;
    reasons: string[];
    moderatorId?: string;
    notes?: string;
  };
}

interface ReviewPublished {
  type: "review.published";
  data: {
    reviewId: string;
    productId: string;
    publishedAt: string;
    moderationDecisionId: string;
  };
}

interface ConsentRevoked {
  type: "reviewer.consent_revoked";
  data: {
    reviewerId: string;
    consentType: string;
    revokedAt: string;
    gdprRequestId?: string;
  };
}

interface SentimentAnalysed {
  type: "review.sentiment_analysed";
  data: {
    reviewId: string;
    sentiment: "positive" | "negative" | "neutral" | "mixed";
    sentimentScore: number;
    themes: string[];
    modelName: string;
    modelVersion: string;
  };
}
```

### Read Models (Projections)

```sql
-- Projection 1: PDP Display (optimised for storefront reads)
CREATE TABLE read_product_reviews (
    product_id      UUID NOT NULL,
    tenant_id       UUID NOT NULL,
    review_id       UUID PRIMARY KEY,
    rating          SMALLINT NOT NULL,
    title           VARCHAR(300),
    body            TEXT NOT NULL,
    reviewer_name   VARCHAR(100),
    verified_purchase BOOLEAN,
    incentivised    BOOLEAN,
    locale          VARCHAR(10),
    media           JSONB DEFAULT '[]',           -- Pre-joined media array
    attributes      JSONB DEFAULT '[]',           -- Pre-joined attribute scores
    helpful_count   INTEGER DEFAULT 0,
    unhelpful_count INTEGER DEFAULT 0,
    brand_response  JSONB,                        -- Pre-joined response
    published_at    TIMESTAMPTZ,
    stream_position BIGINT NOT NULL               -- Last event position processed
);
CREATE INDEX idx_read_reviews_product ON read_product_reviews(product_id, published_at DESC);

-- Projection 2: Aggregate ratings (O(1) PDP reads)
CREATE TABLE read_product_ratings (
    product_id      UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    total_reviews   INTEGER DEFAULT 0,
    average_rating  DECIMAL(3,2),
    distribution    JSONB,                        -- {"1": 12, "2": 8, ...}
    attribute_averages JSONB,                     -- {"fit": 3.8, "quality": 4.2, ...}
    ai_summary      TEXT,
    ai_highlights   JSONB,
    ai_lowlights    JSONB,
    last_review_at  TIMESTAMPTZ,
    stream_position BIGINT NOT NULL
);

-- Projection 3: Moderation queue (optimised for admin workflow)
CREATE TABLE read_moderation_queue (
    review_id       UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    product_title   VARCHAR(500),
    reviewer_email  VARCHAR(255),
    rating          SMALLINT,
    body_preview    VARCHAR(500),
    media_count     INTEGER DEFAULT 0,
    ai_decision     VARCHAR(20),
    ai_confidence   DECIMAL(5,4),
    ai_reasons      TEXT[],
    status          VARCHAR(20),                  -- pending_ai, pending_human, decided
    priority        SMALLINT DEFAULT 0,
    submitted_at    TIMESTAMPTZ,
    stream_position BIGINT NOT NULL
);
CREATE INDEX idx_moderation_queue ON read_moderation_queue(tenant_id, status, priority DESC);

-- Projection 4: Syndication feed (GTIN-keyed for retail matching)
CREATE TABLE read_syndication_reviews (
    review_id       UUID NOT NULL,
    gtin            VARCHAR(14) NOT NULL,
    product_title   VARCHAR(500),
    rating          SMALLINT,
    title           VARCHAR(300),
    body            TEXT,
    reviewer_name   VARCHAR(100),
    verified_purchase BOOLEAN,
    locale          VARCHAR(10),
    published_at    TIMESTAMPTZ,
    media_urls      TEXT[],
    partner_id      UUID,
    syndication_status VARCHAR(20),
    stream_position BIGINT NOT NULL,
    PRIMARY KEY (review_id, gtin)
);

-- Projection 5: Sentiment analytics (for dashboards and alerts)
CREATE TABLE read_sentiment_trends (
    product_id      UUID NOT NULL,
    tenant_id       UUID NOT NULL,
    period          DATE NOT NULL,                -- Daily bucketing
    theme           VARCHAR(100) NOT NULL,
    sentiment       VARCHAR(20) NOT NULL,
    count           INTEGER DEFAULT 0,
    avg_score       DECIMAL(5,4),
    stream_position BIGINT NOT NULL,
    PRIMARY KEY (product_id, period, theme, sentiment)
);
```

### Event Store Schema

```sql
-- Core event store (append-only)
CREATE TABLE event_store (
    global_position BIGSERIAL PRIMARY KEY,
    stream_id       VARCHAR(255) NOT NULL,
    stream_position BIGINT NOT NULL,
    event_type      VARCHAR(100) NOT NULL,
    data            JSONB NOT NULL,
    metadata        JSONB NOT NULL,
    tenant_id       UUID NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_id, stream_position)
);
CREATE INDEX idx_events_stream ON event_store(stream_id, stream_position);
CREATE INDEX idx_events_type ON event_store(event_type, created_at);
CREATE INDEX idx_events_tenant ON event_store(tenant_id, created_at);

-- Subscription checkpoints (for projection processors)
CREATE TABLE projection_checkpoint (
    projection_name VARCHAR(100) PRIMARY KEY,
    last_position   BIGINT NOT NULL DEFAULT 0,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Pros

- **Built-in compliance audit trail**: Every moderation decision, consent change, review edit, and deletion is an immutable event. FTC fake-review audits and GDPR right-to-access requests can be answered by replaying the event stream — no separate audit table needed.
- **Full temporal queries**: "What did this review look like before the edit?" or "Show me every moderation decision ever made for this review" are trivial — just replay events up to a given timestamp.
- **Independent read model scaling**: Each projection is a separate table optimised for its specific query pattern. The PDP projection is denormalised for fast reads; the moderation queue is indexed for admin workflow; the syndication projection is GTIN-keyed. Each can be scaled, cached, and indexed independently.
- **Rebuild and correct read models**: If a projection has a bug or a new read model is needed (e.g., a new analytics dashboard), rebuild it by replaying all events from the store — no data is ever lost.
- **Natural fit for AI pipelines**: AI analysis events (sentiment, theme extraction, summarisation) are just more events in the stream. New AI models can reprocess historical reviews by replaying events, comparing new vs. old results.
- **Webhook/event publishing for free**: The event stream is the single source of truth from which webhooks (review.created, review.moderated) are published — no separate webhook trigger logic needed.
- **GDPR right-to-erasure**: Rather than deleting rows across 10+ tables, emit a ReviewerDataRedacted event that projections process to remove PII from read models while preserving the anonymised audit trail.

## Cons

- **Operational complexity**: Running an event store, multiple projection processors, and ensuring exactly-once processing requires significant infrastructure expertise. This is substantially more complex than a single PostgreSQL database.
- **Eventual consistency**: Read models are updated asynchronously. After submitting a review, there is a brief window where the PDP projection does not yet show the new review. This requires UX consideration (optimistic updates, "review submitted" confirmations).
- **Projection lag under load**: During high-volume periods (Black Friday), projection processors may fall behind, causing stale read models. Monitoring and auto-scaling of projection workers is essential.
- **Query flexibility is constrained**: Ad-hoc queries that do not match an existing projection require either building a new projection or scanning the event store (which is expensive). Exploratory analytics are harder than with a normalised relational database.
- **Storage growth**: The event store grows monotonically. A platform with millions of reviews and dozens of events per review will accumulate billions of events. Snapshotting and archival strategies are needed.
- **Team learning curve**: Event sourcing and CQRS require a mental model shift from CRUD. The team needs to think in terms of commands, events, and projections rather than tables and queries.
- **Testing complexity**: Testing projections requires replaying event sequences, and ensuring idempotency across all projection processors adds test surface area.

---

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Event store | EventStoreDB (purpose-built) or PostgreSQL with append-only table + advisory locks |
| Event bus | Apache Kafka or NATS JetStream for durable event distribution |
| Projection engine | Custom subscription processors (Node.js/TypeScript or Go) |
| Read model store | PostgreSQL for structured projections; Redis for hot caches (PDP ratings) |
| Command validation | Application service layer with domain aggregates |
| Serialisation | CloudEvents 1.0 envelope with JSON payloads |
| Schema registry | Schema Registry (Confluent or Karapace) for event schema evolution |
| Object storage | S3-compatible for review media |
| Monitoring | Track projection lag (last_position vs. event store head) as a key metric |

---

## Migration and Scaling Considerations

- **Event store partitioning**: Partition by tenant_id to distribute write load. EventStoreDB supports category-based subscriptions; Kafka supports topic partitioning by stream prefix.
- **Snapshot strategy**: For streams with many events (e.g., a product with 10,000 reviews), create periodic snapshots of the aggregate state to avoid replaying thousands of events on every command.
- **Projection parallelism**: Run multiple projection workers partitioned by tenant_id, allowing horizontal scaling of read model updates.
- **Event versioning**: Use upcasting (transforming old event shapes to new shapes at read time) to evolve event schemas without rewriting the event store. Schema Registry enforces compatibility.
- **Gradual adoption**: Start with event sourcing for the review and moderation domains (where the audit trail is most valuable) and use traditional CRUD for less audit-sensitive areas (tenant settings, product catalog sync).
- **Cold storage archival**: Move events older than the regulatory retention period (typically 7 years for FTC) to S3/Glacier in Parquet format, keeping the active event store lean.
- **Migration from CRUD**: If migrating from a normalised relational schema, emit synthetic "snapshot" events from existing data to bootstrap the event store, then switch writes to the event-sourced path.
- **Multi-region**: Event stores replicate well to secondary regions (Kafka MirrorMaker, EventStoreDB replication), enabling low-latency read models in multiple geographic regions for global review display.
