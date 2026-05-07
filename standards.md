# Standards & API Reference

> Project: Product Reviews & UGC Platform · Generated: 2026-05-06

## Industry Standards & Specifications

### ISO Standards

- **ISO 20488:2018 — Online consumer reviews: Principles and requirements for their collection, moderation and publication**  
  https://www.iso.org/standard/68193.html  
  The single most directly relevant standard. Defines principles and requirements for collecting, moderating, and publishing consumer reviews. Any serious reviews platform should align with ISO 20488.

- **ISO/IEC 27001:2022 — Information security management systems**  
  https://www.iso.org/standard/82875.html  
  Required for any SaaS platform handling customer PII, purchase data, and reviewer identifiers. Common buyer requirement for enterprise contracts.

- **ISO/IEC 27018:2019 — Code of practice for protection of PII in public clouds**  
  https://www.iso.org/standard/76559.html  
  Relevant where reviewer PII is processed in cloud environments.

- **ISO/IEC 29100:2024 — Privacy framework**  
  https://www.iso.org/standard/85938.html  
  Privacy principles applicable to reviewer data collection and consent.

- **ISO 8601 — Date and time format**  
  https://www.iso.org/iso-8601-date-and-time-format.html  
  Required for timestamps in review submissions, syndication feeds, and APIs.

- **ISO 639-1 / 639-2 / 639-3 — Language codes** and **ISO 3166-1 — Country codes**  
  https://www.iso.org/iso-639-language-code  
  https://www.iso.org/iso-3166-country-codes.html  
  Used for tagging reviewer language and country in multi-locale displays and feeds.

- **ISO 4217 — Currency codes**  
  https://www.iso.org/iso-4217-currency-codes.html  
  For price/value attribute scoring and incentive disclosures.

### W3C & IETF Standards

- **Schema.org Review** — https://schema.org/Review  
  Defines the `Review` type used in JSON-LD/microdata for product page rich results. Required for Google rich snippet eligibility.

- **Schema.org AggregateRating** — https://schema.org/AggregateRating  
  Aggregate score markup that produces star-snippets in Google search results.

- **Schema.org Product** — https://schema.org/Product  
  Parent type into which reviews are embedded for PDP markup.

- **Schema.org Question / Answer** — https://schema.org/Question, https://schema.org/Answer  
  Structured data for product Q&A surfaces.

- **W3C Verifiable Credentials Data Model 2.0** — https://www.w3.org/TR/vc-data-model-2.0/  
  Foundation for portable, signed reviewer identity / verified-purchase assertions in a federated reviews architecture.

- **W3C Decentralized Identifiers (DIDs) v1.0** — https://www.w3.org/TR/did-1.0/  
  Pairs with VCs for reviewer-owned identifiers detached from any single platform.

- **W3C Activity Streams 2.0** — https://www.w3.org/TR/activitystreams-core/  
  Useful as a federation envelope for review activities (Create/Review) across platforms.

- **W3C Web Components / Custom Elements** — https://www.w3.org/TR/components-intro/  
  Recommended foundation for framework-agnostic PDP widgets.

- **W3C WCAG 2.2** — https://www.w3.org/TR/WCAG22/  
  Accessibility requirements for review submission forms and display widgets.

- **RFC 9110 — HTTP Semantics** — https://www.rfc-editor.org/rfc/rfc9110  
  Underlying HTTP semantics for the platform REST API.

- **RFC 8288 — Web Linking** — https://www.rfc-editor.org/rfc/rfc8288  
  Pagination and relation links for review collection endpoints.

- **RFC 7807 — Problem Details for HTTP APIs (and updated RFC 9457)** — https://www.rfc-editor.org/rfc/rfc9457  
  Standard error response shape for the API.

- **RFC 6749 — OAuth 2.0** and **RFC 6750 — Bearer Tokens** — https://www.rfc-editor.org/rfc/rfc6749  
  Authentication for partner/merchant API access.

- **RFC 8414 — OAuth 2.0 Authorization Server Metadata** — https://www.rfc-editor.org/rfc/rfc8414  
  Discovery for OAuth-protected API.

- **RFC 7519 — JSON Web Token (JWT)** — https://www.rfc-editor.org/rfc/rfc7519  
  For stateless tokens, including signed review-submission tokens embedded in request emails.

- **RFC 5322 — Internet Message Format** — https://www.rfc-editor.org/rfc/rfc5322  
  Underlying spec for review-request emails.

- **RFC 8617 — Authenticated Received Chain (ARC)**, **RFC 7489 — DMARC**, **RFC 6376 — DKIM**, **RFC 7208 — SPF**  
  Email authentication required for high deliverability of review-request emails at scale.

### Data Model & API Specifications

- **OpenAPI Specification 3.1** — https://spec.openapis.org/oas/v3.1.0  
  Recommended for the platform's REST API contract.

- **JSON Schema 2020-12** — https://json-schema.org/specification  
  For review/rating/Q&A schemas; OpenAPI 3.1 is fully aligned with JSON Schema 2020-12.

- **JSON-LD 1.1** — https://www.w3.org/TR/json-ld11/  
  For embedding Schema.org review markup on product pages.

- **GraphQL (October 2021 spec)** — https://spec.graphql.org/October2021/  
  Common alternative interface for storefront / headless commerce integrations (matches Shopify Storefront API patterns).

- **AsyncAPI 3.0** — https://www.asyncapi.com/docs/reference/specification/v3.0.0  
  For documenting webhook and event-stream contracts (`review.created`, `review.moderated`, etc.).

- **CloudEvents 1.0** — https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/spec.md  
  Event envelope for webhook payloads — interoperable across consumer platforms.

- **Google Product Reviews Feed Specification** — https://support.google.com/merchants/answer/7045580  
  XML feed format that Google Shopping ingests; mandatory export format for any platform feeding Google Seller/Product Ratings.

- **Schema.org Product Reviews feed (v2.x XML)** — https://support.google.com/merchants/answer/7045996  
  Product-level reviews feed (separate from Seller Ratings feed).

- **GS1 GTIN** — https://www.gs1.org/standards/id-keys/gtin  
  Universal product identifier; required for retail syndication and Google product matching.

- **PIES (Product Information Exchange Standard)** — https://www.autocare.org/industry-standards/data-standards  
  Domain-specific (auto aftermarket) but broadly representative of the syndication-feed conventions retailers expect.

### Security & Authentication Standards

- **OAuth 2.0 (RFC 6749) + OAuth 2.1 draft** — https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/  
  Modern OAuth profile for API authorisation.

- **OpenID Connect Core 1.0** — https://openid.net/specs/openid-connect-core-1_0.html  
  Identity federation for merchant/admin sign-in.

- **OWASP ASVS 4.0.3** — https://owasp.org/www-project-application-security-verification-standard/  
  Security verification baseline for the platform.

- **OWASP API Security Top 10 (2023)** — https://owasp.org/API-Security/editions/2023/en/0x00-introduction/  
  Required reading for the public API surface; reviews APIs are common BOLA/IDOR targets.

- **OWASP LLM Top 10 (2025)** — https://genai.owasp.org/llm-top-10/  
  Relevant to AI moderation, summarisation, and response-drafting features (prompt injection through review text is a real risk).

- **NIST SP 800-63-3 — Digital Identity Guidelines** — https://pages.nist.gov/800-63-3/  
  Identity proofing levels relevant to verified-purchase linkage.

- **NIST AI Risk Management Framework (AI RMF 1.0)** — https://www.nist.gov/itl/ai-risk-management-framework  
  Governance framework for AI moderation and AI-generated review summaries.

- **PCI DSS 4.0** — https://www.pcisecuritystandards.org/  
  Applies only if incentive disbursement involves cardholder data; usually delegated to commerce platform.

### Privacy & Consumer-Protection Frameworks

- **EU GDPR (Regulation 2016/679)** — https://gdpr-info.eu/  
  Reviewer consent, right-to-erasure (challenging when reviews are public), and data-processing agreements.

- **EU Digital Services Act (Regulation 2022/2065)** — https://eur-lex.europa.eu/eli/reg/2022/2065/oj  
  Obligations on platforms hosting user-generated content: notice-and-action mechanisms, transparency reporting, recommender-system disclosures.

- **EU Omnibus Directive 2019/2161 / Modernisation Directive** — https://eur-lex.europa.eu/eli/dir/2019/2161/oj  
  Specifically targets consumer reviews: requires disclosure of how authenticity is verified and bans fake reviews.

- **US FTC 16 CFR Part 465 — Rule on the Use of Consumer Reviews and Testimonials (effective 2024)** — https://www.ftc.gov/legal-library/browse/rules/rule-use-consumer-reviews-testimonials  
  Bans fake reviews, undisclosed insider reviews, suppression of negative reviews, and review hijacking. Direct compliance impact on every reviews platform operating in the US.

- **California CCPA/CPRA** — https://oag.ca.gov/privacy/ccpa  
  Reviewer rights to access/delete data; sale-of-data disclosures.

### MCP Server Specifications

- **Model Context Protocol (MCP) Specification** — https://modelcontextprotocol.io/specification  
  Useful as the integration surface for an AI-native reviews platform: an MCP server exposing review data, moderation queues, and sentiment summaries to client LLMs (e.g., a brand merchandising agent that asks "what are customers saying about SKU 1234 this month?").

- **MCP Tools, Resources, and Prompts model** — https://modelcontextprotocol.io/docs/concepts/architecture  
  Architectural primitives: expose `review.search`, `review.summarise`, `moderation.review`, `qa.answer` as MCP tools.

---

## Similar Products — Developer Documentation & APIs

### Bazaarvoice
- **Description:** Enterprise reviews + retail syndication network covering 1,750+ retailer sites.
- **API Documentation:** https://developer.bazaarvoice.com/conversations-api
- **SDKs/Libraries:** Bazaarvoice Conversations SDKs for iOS (Swift), Android (Kotlin/Java), JS — https://developer.bazaarvoice.com/sdks
- **Developer Guide:** https://developer.bazaarvoice.com/docs
- **Standards:** REST/JSON, XML feeds for syndication, GTIN-keyed product mapping
- **Authentication:** API Passkey (per-environment) + signed user tokens for submission

### Yotpo
- **Description:** Reviews + SMS + Loyalty + Subscriptions DTC commerce suite.
- **API Documentation:** https://apidocs.yotpo.com/reference
- **SDKs/Libraries:** Yotpo JS Widget SDK; community Ruby/PHP clients
- **Developer Guide:** https://core-api.yotpo.com/docs
- **Standards:** REST/JSON, OpenAPI documented; webhooks for review events
- **Authentication:** OAuth 2.0 client-credentials + per-store API key

### PowerReviews
- **Description:** Mid-market reviews with Open Network syndication to mass retailers.
- **API Documentation:** https://developer.powerreviews.com/
- **SDKs/Libraries:** Display SDK (JS); server-side feed integrations
- **Developer Guide:** https://developer.powerreviews.com/getting-started
- **Standards:** REST/JSON, XML/JSON syndication feeds, UPC/GTIN identifiers
- **Authentication:** API key + merchant ID + signed submission tokens

### Trustpilot
- **Description:** Brand-reputation reviews destination plus business APIs.
- **API Documentation:** https://documentation.trustpilot.com/
- **SDKs/Libraries:** TrustBox JS widgets; community Node/Python wrappers
- **Developer Guide:** https://developers.trustpilot.com/
- **Standards:** REST/JSON, OAuth 2.0
- **Authentication:** OAuth 2.0 (Authorization Code + Client Credentials)

### Judge.me
- **Description:** Low-cost Shopify-first reviews with cross-store sharing.
- **API Documentation:** https://judge.me/api/docs
- **SDKs/Libraries:** Judge.me Shopify app; REST clients (community)
- **Developer Guide:** https://judge.me/api/docs/getting-started
- **Standards:** REST/JSON, Shopify metafields, Schema.org markup auto-injection
- **Authentication:** Shop domain + API token

### Junip
- **Description:** Shopify-native modern reviews with strong checkout-extension UX.
- **API Documentation:** https://docs.junip.co/reference (developer reference)
- **SDKs/Libraries:** Shopify theme app extension; webhook clients
- **Developer Guide:** https://help.junip.co/en/collections/3401619-developer-resources
- **Standards:** REST/JSON, Shopify Storefront/Admin APIs, GraphQL via Shopify
- **Authentication:** Shopify OAuth (embedded app) + API key

### Okendo
- **Description:** Shopify-native reviews/surveys/loyalty with unified customer data.
- **API Documentation:** https://api.okendo.io/v1/docs
- **SDKs/Libraries:** Okendo Reviews Widget SDK (JS), Klaviyo connector
- **Developer Guide:** https://help.okendo.io/en/collections/3553022-developers
- **Standards:** REST/JSON, webhooks (CloudEvents-style)
- **Authentication:** OAuth 2.0 + API key

### Stamped.io
- **Description:** Multi-platform reviews + loyalty + NPS suite.
- **API Documentation:** https://developers.stamped.io/
- **SDKs/Libraries:** Stamped JS widget loader; webhook integrations
- **Developer Guide:** https://developers.stamped.io/getting-started
- **Standards:** REST/JSON
- **Authentication:** Public/Private API key pair (HMAC signed requests)

### Reviews.io
- **Description:** Hybrid product + company reviews with Google Shopping focus.
- **API Documentation:** https://api.reviews.co.uk/docs
- **SDKs/Libraries:** Widget JS SDK; webhook receivers
- **Developer Guide:** https://help.reviews.io/category/developers
- **Standards:** REST/JSON, Google Product Reviews XML feed export
- **Authentication:** Store ID + API key

### Trustmary
- **Description:** Multi-source review aggregator + widget A/B tester.
- **API Documentation:** https://trustmary.com/api/v1/docs
- **SDKs/Libraries:** Trustmary widget JS; Zapier app
- **Developer Guide:** https://trustmary.com/help/developers/
- **Standards:** REST/JSON, third-party review imports via Google/Trustpilot/G2 APIs
- **Authentication:** API key (Bearer)

### Loox
- **Description:** Photo/video review specialist with Shopify focus.
- **API Documentation:** https://help.loox.app/article/166-loox-api (limited public API; Shopify-mediated)
- **SDKs/Libraries:** Loox embed JS; Shopify app extension
- **Developer Guide:** https://help.loox.app/category/developers
- **Standards:** Shopify Storefront/Admin APIs, REST/JSON
- **Authentication:** Shopify OAuth + per-store API key

### Site Reviews (open-source reference)
- **Description:** GPL WordPress plugin for self-hosted reviews.
- **API Documentation:** https://niftyplugins.com/plugins/site-reviews/documentation/
- **SDKs/Libraries:** WP REST API extension; PHP filters/actions
- **Developer Guide:** https://niftyplugins.com/plugins/site-reviews/documentation/hooks/
- **Standards:** REST/JSON via WordPress REST API, Schema.org injection
- **Authentication:** WordPress nonces / OAuth via JWT plugins

---

## Notes

- The reviews/UGC space lacks a single dominant interoperability standard for review *portability* — syndication is dominated by closed networks (Bazaarvoice, PowerReviews) using GTIN/UPC-keyed XML/JSON feeds. A standards-track open syndication protocol (W3C Verifiable Credentials + Activity Streams) is an emerging opportunity rather than a settled standard.
- ISO 20488 is the most direct codified standard but adoption is uneven; most commercial platforms describe alignment in marketing materials but do not certify.
- The 2024 US FTC fake-reviews rule and the EU Omnibus Directive together impose hard requirements (incentive disclosure, authenticity verification, ban on suppression of negative reviews) that any new platform should design for from day one.
- For AI-augmented features, NIST AI RMF and OWASP LLM Top 10 are the most actionable governance references; there is not yet a domain-specific standard for AI moderation in UGC.
- Google Product Reviews Feed and Schema.org Review/AggregateRating are the de-facto interoperability surfaces with downstream search engines; conformance is operationally mandatory.
