# Awesome Agentic Commerce [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for agentic commerce protocols: UCP, ACP, AP2, MPP, AMP, A2A, MCP, and WebMCP

This repository is a **reference point** to official resources. It does not own or maintain these protocols. For authoritative information, always consult the official documentation.

Contributions are welcome — please read [CONTRIBUTING.md](./CONTRIBUTING.md) first. In short: this list indexes protocols, not products built on them, and corrections are the most valuable contribution you can make.

Protocol versions and status claims were rechecked on **December 22, 2026**, and every link was requested directly that day. See the [December 7 audit](./RESEARCH-2026-12-07.md) and the [November audit](./RESEARCH-2026-11-13.md) for earlier sources and verification limits; dated announcements describe availability at publication, not necessarily current deployment support.

## Contents

- [What is Agentic Commerce?](#what-is-agentic-commerce)
- [Standards Bodies & Governance](#standards-bodies--governance)
- [UCP - Universal Commerce Protocol](#ucp---universal-commerce-protocol)
- [ACP - Agentic Commerce Protocol](#acp---agentic-commerce-protocol)
- [AP2 - Agent Payments Protocol](#ap2---agent-payments-protocol)
- [MPP - Machine Payments Protocol](#mpp---machine-payments-protocol)
- [AMP - Agentic Mobile Protocol](#amp---agentic-mobile-protocol)
- [A2A - Agent2Agent Protocol](#a2a---agent2agent-protocol)
- [MCP - Model Context Protocol](#mcp---model-context-protocol)
- [WebMCP - Browser-Native Agent Tools](#webmcp---browser-native-agent-tools)
- [Web Bot Auth](#web-bot-auth)
- [Personal Agent Protocol](#personal-agent-protocol)
- [How They Relate](#how-they-relate)
- [Crypto Payment Rails](#crypto-payment-rails)
- [Fiat Payment Rails](#fiat-payment-rails)
- [Integration & Orchestration Layer](#integration--orchestration-layer)
- [Tools & Plugins](#tools--plugins)
- [Developer Tools](#developer-tools)
- [Related Technologies](#related-technologies)
- [Learning Resources](#learning-resources)
  - [Platform Announcements](#-platform-announcements)
- [Market Sizing](#market-sizing)
- [Regulatory Landscape](#regulatory-landscape)
- [Community Resources](#community-resources)
- [Adopters & Partners](#adopters--partners)
- [Contributing](#contributing)

<br>

## What is Agentic Commerce?

Agentic commerce is the emerging paradigm where AI agents act on behalf of users to discover products, compare options, and complete purchases. Instead of humans clicking "buy" buttons on websites, AI assistants like ChatGPT, Gemini, or Copilot can browse catalogs, compare prices, and execute transactions autonomously.

**The Challenge:** Traditional e-commerce assumes a human is directly interacting with a website. When an AI agent acts on behalf of a user, new questions arise:
- How does a merchant know the agent is authorized to buy?
- How can agents from different platforms communicate?
- How do you prove the user actually wanted this purchase?

**The Building Blocks:** Complementary protocols cover commerce (UCP, ACP), authorization evidence (AP2, Verifiable Intent), payment exchange (MPP, x402, L402), mobile wallet payments (AMP), agent communication (A2A), tools (MCP, WebMCP), client identity ([Web Bot Auth](#web-bot-auth)), and personal-agent access to company accounts ([Personal Agent Protocol](#personal-agent-protocol)). These are composable options; a purchase does not have to traverse every protocol.

<br>

## Standards Bodies & Governance

> Governance sources and selected standards updates, checked December 22, 2026

Governance differs by project. Foundation membership, contribution to a standards body, and maintenance of a reference implementation are distinct relationships; contribution does not itself make a draft a completed standard.

| Body | Hosts | Notes |
|------|-------|-------|
| **Agentic AI Foundation (AAIF)** — Linux Foundation | Ten projects, including MCP, A2A, goose, and AGENTS.md | Formed December 9, 2025. Platinum members: AWS, Anthropic, Block, Bloomberg, Cloudflare, Google, Microsoft, OpenAI. Runs an [Agentic Commerce working group](https://github.com/aaif/wg-agentic-commerce). |
| **x402 Foundation** — Linux Foundation | x402 | Announced April 2, 2026 at MCP Dev Summit NA; operational launch July 14, 2026 with 40 founding members (17 premier, incl. Visa, Stripe, Solana Foundation). The [members page](https://x402.org/members/) listed 61 organizations, 19 of them premier, on December 22, 2026. |
| **FIDO Alliance** | Standards work drawing on AP2 and Verifiable Intent | Agentic Authentication TWG and Payments TWG; no public draft as of December 22, 2026. The Verifiable Intent reference repository remains maintained by Mastercard and labeled Draft v0.1. |
| **UCP Governing Council** | UCP | Five seats: permanent members Google and Shopify, plus three elected seats, one held by Stripe since April 28, 2026 ([GOVERNANCE.md](https://github.com/Universal-Commerce-Protocol/.github/blob/main/GOVERNANCE.md)); domain Tech Councils for Shopping, Food, Lodging, and Payments. |
| **OpenAI + Stripe + Meta** | ACP | Lead maintainers listed in [MAINTAINERS.md](https://raw.githubusercontent.com/agentic-commerce-protocol/agentic-commerce-protocol/7fdd78df677a94dce04c770644b0fbbb1401272b/MAINTAINERS.md); the upstream README still names only OpenAI and Stripe. |
| **EMVCo** | Agentic Payments – Framework for Specifications | Draft framework introducing Intent Services. On December 16, 2026 EMVCo reported more than 500 review comments and targeted a Technical Framework for the first half of 2027; not a completed standard. |

### 🎖️ Official Resources

- [Agentic AI Foundation](https://aaif.io/) - AAIF projects and working groups
- [AAIF Formation Announcement](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation) - Linux Foundation, December 2025
- [x402 Foundation Operational Launch](https://www.linuxfoundation.org/press/linux-foundation-announces-operational-launch-of-x402-foundation-to-standardize-internet-native-payments-for-ai-agents-and-applications) - Linux Foundation, July 14, 2026
- [AAIF Agentic Commerce Working Group](https://github.com/aaif/wg-agentic-commerce) - Charter and reports of the foundation's agentic commerce working group
- [FIDO Alliance: Trusted AI Agent Interactions](https://fidoalliance.org/fido-alliance-to-develop-standards-for-trusted-ai-agent-interactions/) - Working group formation
- [FIDO Alliance and Agentic AI](https://fidoalliance.org/fido-alliance-agentic-ai/) - Scope of the Agentic Authentication and Payments working groups, which build on the AP2 and Verifiable Intent contributions
- [Building the Trust Layer with AP2 and Verifiable Intent](https://fidoalliance.org/building-the-trust-layer-for-agentic-payments-with-ap2-and-verifiable-intent/) - FIDO Alliance
- [EMVCo Agentic Payments Framework](https://www.emvco.com/news-publications/emvco-requests-feedback-on-framework-for-secure-interoperable-and-scalable-card-based-agentic-payments/) - September 1, 2026 announcement of the draft and public review
- [EMVCo November Framework Update](https://www.emvco.com/news-publications/advancing-secure-agentic-payments-highlights-from-the-emvco-hanoi-board-of-advisors-meeting/) - November 10, 2026 update on feedback and potential specifications
- [EMVCo December Framework Update](https://www.emvco.com/news-publications/from-emv-chip-to-agentic-payments-highlights-from-the-emvco-vancouver-technical-meeting/) - December 16, 2026: more than 500 review comments; Technical Framework targeted for the first half of 2027
- [Building Trust in Agentic Commerce](https://newsroom.bankofamerica.com/content/newsroom/press-releases/2026/09/global-banks-collaborate-on-principles-for-trusted-agentic-comme) - September 22, 2026 industry principles from ASB, Bank of America, Capital One, Commonwealth Bank, ING, and NatWest; not regulation or a protocol specification

<br>

## UCP - Universal Commerce Protocol

> End-to-end commerce standard for AI agent transactions

**Governance:** UCP Governing Council — see [official announcements](https://ucp.dev/documentation/announcements/) for council membership and the [repository](https://github.com/Universal-Commerce-Protocol/ucp) for project roles
**Latest release:** [v2026-08-25](https://github.com/Universal-Commerce-Protocol/ucp/releases/tag/v2026-08-25) — multi-vertical refactor, vendor-neutral 3DS2, payment schedules; [release history](https://github.com/Universal-Commerce-Protocol/ucp/releases) checked December 22, 2026
**Cadence:** quarterly releases (agreed by the Technical Council, July 2026). Open [milestones](https://github.com/Universal-Commerce-Protocol/ucp/milestones): `2027-01-07` (11 open items and no release branch on December 22) and `2027-03-30`. A milestone date is a plan, not a release

### What is UCP?

UCP is "the common language for platforms, agents, and businesses." It defines building blocks for the entire commerce journey—from product discovery to checkout to order tracking—through a single, standardized interface.

**Key Concepts:**
- **Checkout** - Unified checkout sessions supporting complex cart logic, dynamic pricing, and tax calculations
- **Identity Linking** - OAuth 2.0-based secure connections between agents and user accounts (loyalty programs, saved addresses)
- **Order Management** - Real-time webhooks for shipment tracking, returns, and post-purchase updates

**Why it matters:** Without UCP, every agent platform would need custom integrations with every merchant (N×N problem). UCP collapses this into a single standard that any agent can use with any UCP-enabled merchant.

### 🆕 What Changed in v2026-08-25

The August 2026 release is the point where UCP stopped being shopping-shaped and became a general commerce protocol. It carries **breaking changes** — treat it as a migration, not a bump.

**Breaking:**
- **Payment moved out of `shopping` into `common`** — `split_payments`, `payment_terms`, and `ap2_mandates` now live under `dev.ucp.common.payment.*`
- **Spec reorganized into domain verticals**, with shared primitives under `common/types/`
- **Buyer consent restructured** from fixed booleans into a dynamic map keyed by reverse-DNS identifiers (`dev.ucp.consent.*`) returning `consent_purpose` objects
- **`signing_keys[]` removed**; `keys[]` (JWK Set) is now the sole canonical signing key field
- **Fulfillment schema restructured** — `allows_` prefixes dropped, `multi_destination` remodeled from map to array, `fulfillment_option.description` upgraded to a structured object
- **Fractional quantities** — `quantity` is now `anyOf` integer or a structured `measure.json` object, with sale-basis pricing steps
- **Structured request constraints** — static schemas replaced by response-carried `$requestConstraints` with JSONPath targeting

**New capabilities:**
- **Actions primitive** — a horizontal `actions[]` array for out-of-band requests such as authentication
- **Vendor-agnostic 3D Secure (3DS2)** — Device Data Collection and Challenge flows, no vendor lock-in
- **Location search & lookup** — physical store search with geocoding, plus standardized operating hours with timezone handling
- **Payment schedules** — deferred payments, deposits, installments
- **Split payments** — multi-instrument checkout
- **Capability versioning** — formal date-based versioning and forward-compatibility guidelines

### 🏛️ Governance & Domain Councils

UCP expanded from a single spec into a multi-vertical program with dedicated councils:

| Council | Formed | Inaugural Members |
|---------|--------|-------------------|
| **Food** | July 16, 2026 | Block (Square), DoorDash, Google, Toast, Uber Eats |
| **Lodging** | August 11, 2026 | Amadeus, Booking.com, Expedia, Google, Hilton, Marriott, Trip.com |
| **Payments** | September 2, 2026 | Adyen, Ant International, Coinbase, Global Payments, Google, PayPal, Shopify, Stripe |

- **Governing Council** — five seats: permanent members Google and Shopify, and three elected seats; Stripe joined as an elected member on April 28, 2026
- **Shopping Tech Council** — 16 seats after the April 24, 2026 expansion (announced as the "Technical Committee"), adding Amazon, Meta, Microsoft, Salesforce, and Stripe

**Forming (as minuted December 16, 2026; rosters not yet published):**
- **Local Services** and **B2B Procurement** Tech Councils, each to start with 12 of 16 seats filled
- **Regional working groups** for APAC, EMEA, and LATAM, pending co-chair confirmation
- **Working groups** for Buy Now, Pay Later and Card Network Tokenization (charters approved November 26), and Agentic Donations (charter approved October 30)
- A **UCP Incubator** proposal for emerging domains ([#1192](https://github.com/Universal-Commerce-Protocol/ucp/issues/1192)), with no decision recorded

- [UCP Announcements](https://ucp.dev/documentation/announcements/) - Council formations and release notices
- [UCP Governance](https://github.com/Universal-Commerce-Protocol/.github/blob/main/GOVERNANCE.md) - Council seat allocation, election rules, and decision process
- [UCP Meeting Minutes](https://github.com/Universal-Commerce-Protocol/meeting-minutes) - Governing Council and Tech Council minutes, charters, and roster decisions

### 📊 Adoption Signal

The [UCP Checker November 2026 report](https://ucpchecker.com/blog/state-of-agentic-commerce-november-2026), dated November 30, is a third-party crawler snapshot of discoverable storefronts and declared capabilities. It reports valid UCP profiles on about 31.8% of roughly 3.7 million live ecommerce sites it checked, and on 4.6% of the top 10,000 by traffic; these are the publisher's own figures for its sample. Endpoint discovery does not establish active checkout usage, completed purchases, or current market-wide adoption.

### 🎖️ Official Resources

- [UCP Documentation](https://ucp.dev/) - Protocol overview and guides
- [UCP GitHub](https://github.com/Universal-Commerce-Protocol/ucp) - Specification and source
- [UCP Specification](https://ucp.dev/specification/overview/) - Technical spec
- [UCP Playground](https://ucp.dev/latest/specification/shopping/playground/) - Interactive testing
- [UCP Roadmap](https://ucp.dev/documentation/roadmap/) - Development roadmap
- [UCP Core Concepts](https://ucp.dev/documentation/core-concepts/) - Foundational model
- [UCP and AP2](https://ucp.dev/documentation/ucp-and-ap2/) - How UCP uses AP2 for payment authorization
- [UCP Versioning](https://ucp.dev/versioning/) - Version and capability-versioning policy
- [Schema Authoring](https://ucp.dev/documentation/schema-authoring/) - Writing UCP schemas
- [Stripe UCP Integration](https://docs.stripe.com/agentic-commerce/protocols/ucp) - Stripe's UCP integration documentation

### 🔌 Tools & Plugins

- [UCP Claude Code Plugin](https://github.com/OrcaQubits/agentic-commerce-skills-plugins/tree/main/ucp-agentic-commerce) - Claude Code plugin for UCP development

### 🏪 Google Merchant Integration

**Implementation version:** Google's native-checkout guide resolves to the **`2026-04-08`** implementation reference, checked December 22, 2026. Build to the version and capabilities documented for the particular Google surface; the current UCP release does not establish support for every August capability in that integration. Google has moved its embedded-checkout guide to an archive path.

- [Google Merchant UCP Guide](https://developers.google.com/merchant/ucp) - Google integration docs
- [UCP Guides Overview](https://developers.google.com/merchant/ucp/guides/overview) - Google's guides for profiles, native checkout, carts, identity linking, MCP transport, and order lifecycle
- [Native Checkout Guide](https://developers.google.com/merchant/ucp/implementation/2026-04-08/native-checkout-api) - Google's versioned native checkout implementation
- [UCP FAQ](https://developers.google.com/merchant/ucp/faq) - Frequently asked questions

### 🐍 SDKs & Implementations

- [UCP Reference Implementation](https://github.com/Universal-Commerce-Protocol/ucp/tree/main/reference) - Example business and platform over REST and MCP, kept in the specification repository and tested against the draft specification
- [UCP Samples](https://github.com/Universal-Commerce-Protocol/samples) - Sample store and platform pinned to ratified releases; the Python sample targets `2026-04-08` and is marked transitional
- [UCP Python SDK](https://github.com/Universal-Commerce-Protocol/python-sdk) - Official Python SDK; `v20260825.0.0` released December 4, 2026
- [UCP JavaScript SDK](https://github.com/Universal-Commerce-Protocol/js-sdk) - Official JavaScript SDK; `v20260825.0.0` released December 4, 2026
- [UCP Schema Validator](https://github.com/Universal-Commerce-Protocol/ucp-schema) - Official tool that composes, resolves, and validates UCP schemas and payloads
- [UCP Conformance Tests](https://github.com/Universal-Commerce-Protocol/conformance) - Compliance testing, including checkout, cart, and catalog tools over MCP
- [Shopify UCP](https://shopify.engineering/ucp) - Shopify's implementation
- [Shopify Agent Docs](https://shopify.dev/docs/agents) - Shopify agent integration
- [Shopify UCP Buyer Consent](https://shopify.dev/changelog/posts/checkout-mcp-and-cart-mcp-now-support-ucp-buyer-consent) - October 16, 2026 support for `dev.ucp.shopping.buyer_consent` in Checkout MCP and Cart MCP on UCP `2026-08-25`
- [Shopify UCP Location Search and Lookup](https://shopify.dev/changelog/posts/discover-a-merchant-s-retail-stores-with-ucp-location-search-and-lookup) - October 22, 2026 store discovery; checkout for pickup at the selected location is not supported
- [Shopify UCP Permalinks](https://shopify.dev/changelog/posts/cart-and-checkout-permalinks-now-support-ucp-at-buy) - October 28, 2026 support for `dev.ucp.shopping.permalink` at the `/buy` endpoint
- [Shopify: Storefront MCP Tool Deprecated for UCP Ask](https://shopify.dev/changelog/posts/storefront-mcp-policies-and-faqs-tool-is-being-deprecated-in-favor-of-ucp-mcp-ask-tool) - Migrate to UCP MCP's `ask_business` tool, which implements the draft `dev.ucp.common.ask` capability, by January 15, 2027
- [WooCommerce 11.4 Release Notes](https://developer.woocommerce.com/2026/12/17/woocommerce-11-4-release-notes/) - December 17, 2026; UCP support in WooCommerce core lets assistants search a store's catalog, build a cart, and check out

### 📰 Announcements

- [Under the Hood: UCP](https://developers.googleblog.com/under-the-hood-universal-commerce-protocol-ucp/) - Google Developers Blog
- [Agentic Commerce Tools](https://blog.google/products/ads-commerce/agentic-commerce-ai-tools-protocol-retailers-platforms/) - Google Blog
- [Shopify: AI Commerce at Scale](https://www.shopify.com/news/ai-commerce-at-scale) - Shopify announcement
- [Gemini Enterprise for CX](https://cloud.google.com/transform/a-new-era-agentic-commerce-retail-ai) - Google Cloud agentic retail platform
- [NRF 2026: The AI Platform Shift](https://blog.google/company-news/inside-google/message-ceo/nrf-2026-remarks/) - Google CEO remarks at NRF 2026
- [Open Rails for Agentic Commerce at OSS NA 2026](https://opensource.googleblog.com/2026/06/open-rails-for-agentic-commerce-at-open-source-summit-north-america-2026.html) - Google Open Source Blog, June 2026 — UCP keynote at Open Source Summit North America
- [Shopify Spring '26 Edition: Agentic Commerce for Every Developer](https://www.shopify.com/news/spring-26-edition-dev) - June 2026 — UCP access opens to all developers; agent profiles self-register in the Developer Dashboard against a public MCP endpoint, no approval gate
- [UCP v2026-08-25 Release Notes](https://github.com/Universal-Commerce-Protocol/ucp/releases/tag/v2026-08-25) - Full changelog for the August release
- [SEJ: UCP Releases Spec Update With Schema Changes](https://www.searchenginejournal.com/ucp-releases-spec-update-with-schema-changes/587590/) - Coverage of the August schema changes
- [Bringing UCP Direct Checkout to YouTube Ads and Beyond](https://blog.google/products-and-platforms/products/shopping/ucp-checkout-expansion/) - Google, December 10, 2026 — UCP-powered checkout in US YouTube Ads, onboarding through BigCommerce, Salesforce, and Stripe, and Shopify's expansion to eligible merchants in the US, Canada, and Australia

<br>

## ACP - Agentic Commerce Protocol

> Open standard for programmatic commerce between AI agents and businesses

**Maintainers:** OpenAI, Stripe, Meta — per the [lead maintainer file](https://raw.githubusercontent.com/agentic-commerce-protocol/agentic-commerce-protocol/7fdd78df677a94dce04c770644b0fbbb1401272b/MAINTAINERS.md); the upstream README still names only OpenAI and Stripe
**Latest published snapshot:** `2026-04-17` (beta; cart, feed, orders, authentication, MCP compatibility) — [spec directory](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/tree/main/spec) checked December 22, 2026; proposed work also sits in `unreleased/`
**Status:** Beta, Apache 2.0, date-based versioning

### What is ACP?

ACP defines interfaces for agent-assisted commerce, including checkout, product feeds, and delegated payments. It initially powered ChatGPT's Instant Checkout experience. OpenAI's March 2026 product update shifted emphasis toward discovery and merchant-controlled checkout; that product change does not remove the protocol's checkout specification.

**Key Concepts:**
- **Shared Payment Token (SPT)** - A secure, one-time-use token that lets agents initiate payments without ever seeing the user's card number. The token is scoped to a specific merchant and cart total.
- **Agentic Checkout** - A REST API with an optional MCP binding; the [checkout schema](https://raw.githubusercontent.com/agentic-commerce-protocol/agentic-commerce-protocol/7fdd78df677a94dce04c770644b0fbbb1401272b/spec/2026-04-17/openapi/openapi.agentic_checkout.yaml) defines five operations across four paths: create, update, retrieve, complete, and cancel
- **Delegated Payment** - The flow where Stripe (or another PSP) issues an SPT, and the agent passes it to the merchant to complete the transaction

**Why it matters:** Delegated payment tokens reduce the agent's exposure to raw card credentials. Tokenization alone does not establish an integration's PCI compliance; responsibilities depend on the payment flow and systems involved.

### 📌 Current Status (December 22, 2026)

Keep published specifications, repository work, and platform product availability separate:

- **Latest published snapshot remains `2026-04-17`.** Dated spec directories are `2025-09-29`, `2025-12-12`, `2026-01-16`, `2026-01-30`, `2026-04-17`. Proposed work is staged in `unreleased/`.
- **OpenAI changed the checkout experience.** Its [March 24 announcement](https://openai.com/index/powering-product-discovery-in-chatgpt/) describes expanding ACP for product discovery and connecting users to merchant-owned checkout. It does not quantify Instant Checkout sales or establish that ACP is now discovery-only.
- **ChatGPT Wallet is a separate payment path.** OpenAI's [November 13 announcement](https://openai.com/index/introducing-chatgpt-wallet/) describes agents paying with card-network tokens that work with existing checkout flows, first for US Pro subscribers and, from [December 2](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/), US Plus. The announcement does not present Wallet as an ACP feature.
- **No merge to `main` since July 18, 2026.** The repository head is still the revision pinned above. New proposals continued to arrive in December, including signed responses and seller key discovery ([#346](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/issues/346)); an unmerged queue is not a statement about the protocol's future.
- **PayPal integrates both commerce protocols.** Its [Agent Ready overview](https://developer.paypal.com/agent-ready/overview) lists an ACP integration for ChatGPT and UCP integrations for Google AI Mode and Gemini.
- **Meta integration is separately documented.** [Stripe's Facebook checkout announcement](https://stripe.com/newsroom/news/checkout-for-facebook) describes that integration; it does not establish that every Meta shopping surface uses ACP.
- ⚠️ **Naming collision to watch:** the widely-cited "2026-07-28" release is the **MCP** specification, *not* ACP. Several secondary sources conflate the two.

### 🎖️ Official Resources

- [Agentic Commerce Portal](https://www.agenticcommerce.dev/) - Main hub
- [ACP GitHub](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol) - Draft spec and examples
- [OpenAI Commerce Partner Playbook](https://developers.openai.com/commerce/) - OpenAI's merchant documentation for commerce in ChatGPT; the pages read on December 22, 2026 do not reference ACP
- [Stripe Agentic Commerce Documentation](https://docs.stripe.com/agentic-commerce) - Stripe's integration overview across supported protocols
- [Stripe ACP Documentation](https://docs.stripe.com/agentic-commerce/protocols/acp) - Stripe's ACP page, naming Stripe, OpenAI, and Meta as creators and linking the `2026-04-17` specifications

### 🔌 Tools & Plugins

- [ACP Claude Code Plugin](https://github.com/OrcaQubits/agentic-commerce-skills-plugins/tree/main/acp-agentic-commerce) - Claude Code plugin for ACP development

### 📋 Specifications

All OpenAPI specs below are from the latest published snapshot, `2026-04-17`; the protocol remains beta.

- [Spec Directory (all versions)](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/tree/main/spec) - Every dated snapshot plus `unreleased/`
- [Agentic Checkout Spec](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/main/spec/2026-04-17/openapi/openapi.agentic_checkout.yaml) - Checkout OpenAPI spec
- [Agentic Checkout Webhook Spec](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/main/spec/2026-04-17/openapi/openapi.agentic_checkout_webhook.yaml) - Webhook events
- [Cart Spec](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/main/spec/2026-04-17/openapi/openapi.cart.yaml) - Cart OpenAPI spec
- [Feed Spec](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/main/spec/2026-04-17/openapi/openapi.feed.yaml) - Product feed OpenAPI spec
- [Delegated Payment Spec](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/main/spec/2026-04-17/openapi/openapi.delegate_payment.yaml) - Payment OpenAPI spec
- [Delegated Authentication Spec](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/main/spec/2026-04-17/openapi/openapi.delegate_authentication.yaml) - Authentication OpenAPI spec
- [MCP Binding](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/main/docs/mcp-binding.md) - How ACP maps onto MCP
- [Governance Model](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/main/docs/governance.md) - Protocol governance
- [Operating Model](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/main/docs/operating-model.md) - How the spec is developed
- [SEP Guidelines](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/main/docs/sep-guidelines.md) - Spec Enhancement Proposal process

### 🛍️ For Merchants

> OpenAI reorganized its merchant guides into a Commerce Partner Playbook. As read on December 22, 2026, the playbook pages do not reference ACP; they are listed here because this section linked their predecessors.

- [Partner Playbook Overview](https://developers.openai.com/commerce/guides/overview) - OpenAI's merchant steps for commerce in ChatGPT
- [Submit Product Feeds](https://developers.openai.com/commerce/guides/submit-product-feeds) - Product feed submission for discovery
- [Accept Payments](https://developers.openai.com/commerce/guides/accept-payments) - Accepting ChatGPT Wallet payments in an existing checkout
- [Agent Access](https://developers.openai.com/commerce/agent-access) - Allowing ChatGPT's cloud browser, with Web Bot Auth verification details
- [Product Feed Schema](https://developers.openai.com/commerce/specs/file-upload/products) - Feed schema reference
- [ChatGPT Merchant Program](https://chatgpt.com/merchants) - Product-feed application for discovery in ChatGPT; names ACP and states the move away from standalone Instant Checkout

### 📰 Announcements

- [Buy it in ChatGPT](https://openai.com/index/buy-it-in-chatgpt/) - OpenAI announcement
- [Stripe Instant Checkout](https://stripe.com/newsroom/news/stripe-openai-instant-checkout) - Stripe announcement
- [Developing an Open Standard](https://stripe.com/blog/developing-an-open-standard-for-agentic-commerce) - Stripe Blog
- [Stripe Commerce Solutions](https://stripe.com/blog/introducing-our-agentic-commerce-solutions) - Stripe solutions
- [Powering Product Discovery in ChatGPT](https://openai.com/index/powering-product-discovery-in-chatgpt/) - OpenAI's pivot from Instant Checkout to merchant-controlled checkout, March 2026
- [Stripe: Checkout for Facebook](https://stripe.com/newsroom/news/checkout-for-facebook) - Meta native checkout powered by Stripe over ACP

<br>

## AP2 - Agent Payments Protocol

> Secure payment authorization for agent-led transactions using cryptographic mandates

**Maintainers:** Google publishes the specification and SDK in [`google-agentic-commerce/AP2`](https://github.com/google-agentic-commerce/AP2); contributed to the FIDO Alliance in April 2026, where standardization continues
**Ecosystem:** See [official project documentation](https://ap2-protocol.org/) for participants and implementation resources
**Latest version:** v0.2.0, released April 28, 2026 (introduces "Human Not Present" autonomous payments) — [changelog](https://github.com/google-agentic-commerce/AP2/blob/main/CHANGELOG.md) checked December 22, 2026; no commits to `main` since April 29, 2026
**Standardization:** Work through the FIDO Agentic Authentication TWG and Payments TWG is distinct from the repository's release history; no public FIDO draft as of December 22, 2026
**Deployment:** On November 17, 2026 Google said Gemini "now uses the Agent Payments Protocol (AP2) to make purchases", with UCP to follow; its December 14 Gemini agent post says checkout "will soon be powered by" UCP and does not mention AP2
**Roadmap:** Digital wallets, push payment methods (UPI, PIX), digital currencies

### What is AP2?

AP2 models how payment participants verify authorization when an agent makes a purchase, including when the user is absent.

AP2 introduces **Mandates**: cryptographically signed, tamper-evident records of authorization. A valid signature verifies the signed record; it does not guarantee that a system correctly interpreted the user's wishes.

> ⚠️ **Terminology change (2026):** what earlier documentation called the **Cart Mandate** is now the **Checkout Mandate**. The spec site was reorganized under `/ap2/*` paths and older `/topics/*` and `/specification/` URLs no longer resolve. Material written before mid-2026 — including most tutorials — still uses the old names.

**Key Concepts:**
- **Checkout Mandate** *(formerly Cart Mandate)* - Authorizes checkout completion; its closed form includes a merchant-signed Checkout object
- **Payment Mandate** - Authorizes payment for the checkout and carries payment details or constraints for verification by payment participants
- **Open and Closed Mandates** - Both mandate types have open and closed forms: open mandates express constraints for later execution, while closed mandates bind concrete checkout or payment details. The current model has two primary types, not a third Intent Mandate type
- **Agent Authorization Framework** - A distinct specification section covering how an agent's authority is established and verified.

**Roles:** Shopping Agent (discovery, checkout construction, execution) · Credential Provider (sources credentials, verifies agent authorization) · Merchant (catalog, fulfillment) · Merchant Payment Processor · **Trusted Surface** (the UI that obtains user consent before a mandate is created) · Network and Issuer.

**Positioning:** AP2 now describes itself as an extension for **A2A, MCP, and UCP** — the explicit UCP alignment is newer than the original framing.

**Why it matters:** Mandates provide evidence that payment participants can verify against authorization constraints. They support audit and dispute handling without independently determining legal liability. See the [mandate model](https://ap2-protocol.org/ap2/specification/).

### 🎖️ Official Resources

- [AP2 Documentation](https://ap2-protocol.org/) - Protocol overview
- [AP2 Executive Summary](https://ap2-protocol.org/overview/) - Roles, mandates, and model
- [AP2 GitHub](https://github.com/google-agentic-commerce/AP2) - Samples and demos
- [AP2 Specification](https://ap2-protocol.org/ap2/specification/) - Technical spec

### 🔌 Tools & Plugins

- [AP2 Claude Code Plugin](https://github.com/OrcaQubits/agentic-commerce-skills-plugins/tree/main/ap2-agentic-payments) - Claude Code plugin for AP2 development

### 📚 Key Topics

- [Agent Authorization Framework](https://ap2-protocol.org/ap2/agent_authorization/) - How agent authority is established and verified
- [Flows](https://ap2-protocol.org/ap2/flows/) - Human-present and human-not-present transaction flows
- [Checkout Mandate](https://ap2-protocol.org/ap2/checkout_mandate/) - Authorizing checkout completion (formerly Cart Mandate)
- [Payment Mandate](https://ap2-protocol.org/ap2/payment_mandate/) - Open and closed payment authorization, including recurrence and budget constraints
- [Security and Privacy Considerations](https://ap2-protocol.org/ap2/security_and_privacy_considerations/) - Security model
- [Implementation Considerations](https://ap2-protocol.org/ap2/implementation_considerations/) - Practical guidance
- [FAQ](https://ap2-protocol.org/faq/) - Common questions
- [Glossary](https://ap2-protocol.org/glossary/) - Terminology

### 💻 Code Samples

> The repository was reorganized in 2026: `samples/` moved under `code/`, and an SDK and web client were added.

- [Code Samples](https://github.com/google-agentic-commerce/AP2/tree/main/code/samples) - Human-present and human-not-present flows, cards and x402 variants, Android digital payment credentials
- [AP2 SDK](https://github.com/google-agentic-commerce/AP2/tree/main/code/sdk) - Reference SDK
- [Web Client](https://github.com/google-agentic-commerce/AP2/tree/main/code/web-client) - Browser reference client
- [CHANGELOG](https://github.com/google-agentic-commerce/AP2/blob/main/CHANGELOG.md) - Authoritative version history

### 📰 Announcements

- [Announcing AP2](https://cloud.google.com/blog/products/ai-machine-learning/announcing-agents-to-payments-ap2-protocol) - Google Cloud Blog
- [Google Donates AP2 to FIDO Alliance](https://blog.google/products-and-platforms/platforms/google-pay/agent-payments-protocol-fido-alliance/) - April 2026, also announces v0.2 with "Human Not Present" flow
- [FIDO Alliance Forms Agentic Standards Working Groups](https://fidoalliance.org/fido-alliance-to-develop-standards-for-trusted-ai-agent-interactions/) - April 28, 2026 — New **Agentic Authentication TWG** (chaired by CVS Health, Google, OpenAI; vice-chaired by Amazon, Google, Okta) and existing **Payments TWG** (chaired by Mastercard, Visa) will develop interoperable standards from AP2 + Mastercard's Verifiable Intent
- [Gemini Uses AP2 for Purchases](https://blog.google/innovation-and-ai/products/gemini-app/tasks-in-gemini-free-new-features/) - Google, November 17, 2026 — Gemini purchases through AP2 with Google Pay and network tokens, with UCP integration described as next

<br>

## MPP - Machine Payments Protocol

> Open standard for autonomous agent micropayments

**Co-Authors:** Stripe, Tempo
**Launched:** March 18, 2026, alongside Tempo mainnet
**Documentation:** [mpp.dev](https://mpp.dev); [specification index](https://paymentauth.org/) — checked December 22, 2026
**Standards status:** the core [Payment HTTP Authentication Scheme](https://datatracker.ietf.org/doc/draft-httpauth-payment/) is an individual Internet-Draft (`-01`, September 9, 2026), not adopted by an IETF working group as of December 22, 2026

### What is MPP?

MPP is an open, HTTP-native standard for autonomous agent micropayments. A server answers an unpaid request with HTTP `402` and payment requirements; the agent authorizes, retries, and receives the resource plus a receipt. It introduces a **sessions primitive** that allows AI agents to initiate, manage, and settle small-value transactions without human intervention at each step.

**Key Concepts:**
- **Sessions** - A primitive that bundles multiple micropayments into a single authorized context, reducing friction for high-frequency agent transactions
- **Streaming payments** - Added as a first-class primitive at Stripe Sessions 2026 (April 29–30). Bills per-token, per-second, or per-call usage in real time against a stablecoin balance
- **Micropayments** - Designed for small-value, high-volume payments typical of agent-to-agent and agent-to-service interactions
- **Payment Methods** - A method-independent HTTP authentication framework with separate specifications for methods including card, Stripe, Tempo, and Lightning; credential mechanisms and limits depend on the method and implementation

**Relationship to x402:** Both define payment exchanges over HTTP. MPP's cryptographic mechanisms depend on its [payment method](https://paymentauth.org/), so EIP-3009 or Permit2 is not a universal MPP substrate. x402 also documents [usage-based charging](https://docs.x402.org/schemes/upto) and [batch settlement](https://docs.x402.org/schemes/batch-settlement); compare specific methods, schemes, and SDK support rather than attributing those capabilities exclusively to MPP.

**Why it matters:** As AI agents consume paid APIs, purchase digital goods, and transact with other agents autonomously, traditional checkout flows break down. MPP provides a purpose-built payment layer for machine-to-machine commerce at scale.

### 🎖️ Official Resources

- [MPP Protocol Site](https://mpp.dev) - Official documentation and implementation guides
- [MPP Specifications](https://paymentauth.org/) - Payment authentication, payment methods, discovery, and transport drafts
- [Payment HTTP Authentication Draft](https://paymentauth.org/draft-httpauth-payment-01.html) - Method-independent HTTP payment authentication
- [Payment HTTP Authentication on IETF Datatracker](https://datatracker.ietf.org/doc/draft-httpauth-payment/) - Revision history and standards status of the core draft
- [MPP Governance](https://mpp.dev/governance) - How the core specification and payment-method specifications are maintained
- [MPP SDKs](https://mpp.dev/sdk) - TypeScript, Python, Rust, Go, and Ruby SDKs with a feature-support matrix
- [MPP Expanded Identity Primitives](https://mpp.dev/blog/expanded-identity-primitives) - November 11, 2026 SDK update for optional identity verification alongside the core payment flow
- [Stripe Blog: Introducing MPP](https://stripe.com/blog/machine-payments-protocol) - Launch announcement
- [MPP Stripe Docs](https://docs.stripe.com/payments/machine/mpp) - Integration documentation
- [Machine Payments Sample App](https://github.com/stripe-samples/machine-payments) - Complete reference implementation
- [`mppx` CLI](https://www.npmjs.com/package/mppx) - Server SDK and `mppx validate` conformance checker
- [Visa Card Spec & SDK for MPP](https://corporate.visa.com/en/sites/visa-perspectives/innovation/visa-card-specification-sdk-for-machine-payments-protocol.html) - Visa card specification and SDK

### 🔌 Tools & Plugins

- [MPP Claude Code Plugin](https://github.com/OrcaQubits/agentic-commerce-skills-plugins/tree/main/stripe-mpp) - Claude Code plugin for MPP development

### 📰 Announcements

- [Fortune: Tempo Blockchain + MPP Launch](https://fortune.com/2026/03/18/stripe-tempo-paradigm-mpp-ai-payments-protocol/) - Stripe and Tempo partnership
- [PYMNTS: Visa Scales via MPP](https://www.pymnts.com/news/payment-methods/2026/visa-scales-agentic-commerce-through-stripe-protocol-collaboration/) - Visa scaling through MPP collaboration
- [Everything We Announced at Sessions 2026](https://stripe.com/blog/everything-we-announced-at-sessions-2026) - Stripe, April 2026 — streaming payments added to MPP
- [Machine Payments and the Protocols Behind Agentic Commerce](https://stripe.com/sessions/2026/machine-payments-and-the) - Stripe Sessions 2026 talk
- [Forrester: Why MPP Signals a Turning Point for Micropayments](https://www.forrester.com/blogs/why-stripes-machine-payments-protocol-signals-a-turning-point-for-micropayments) - Analyst perspective

<br>

## AMP - Agentic Mobile Protocol

> Open-source mobile-first agentic payment framework for digital wallets, super apps, and wearables

**Maintainers:** Ant International (Alipay+ ecosystem)
**Launched:** April 2026; Phase I partners announced September 2026
**Repository activity:** last commit September 23, 2026, checked December 22, 2026

### What is AMP?

AMP is an agentic payment framework for mobile interfaces, digital wallets, and super apps. Its reference implementation includes mandate-chain libraries and examples for human-present and autonomous payments.

**Key Concepts:**
- **KYA (Know Your Agent) Framework** - Establishes an agent's digital identity and certifies its authorized capabilities, parallel to KYC for humans
- **Agent Trust Rating** - Dynamic risk-management score that determines an agent's trustworthiness and controls its level of autonomy
- **Money-back Guarantee** - Launch materials describe refund protection for payment partners in account-takeover cases; consult the applicable program terms for coverage
- **Cross-device Compatibility** - Designed for non-card form factors absent from traditional payment rails

**Why it matters:** The Alipay+ network reaches 1.8B user accounts and 150M merchants globally — primarily across APAC. AMP gives this footprint an agentic-commerce layer and complements card-based protocols (Visa TAP, Mastercard Agent Pay) for emerging markets where mobile wallets dominate.

### 🎖️ Official Resources

- [AMP GitHub](https://github.com/ant-intl/AMP) - Official protocol documentation, Python libraries, tests, and human-present and autonomous payment samples

### 🚀 Phase I Partners (September 2026)

Ant International announced its Phase I partners in September 2026. Its own wording describes partners working with AMP on their agentic commerce plans, not a completed production deployment:

- **10 Alipay+ digital wallets**, together serving ~1.5B user accounts
- **7 acquiring partners**: Adyen, Allinpay, Checkout.com, Fiserv, Global Payments, Nuvei, Worldline
- **NETS** signed a memorandum of understanding in November 2026 to become the first national payment rail to join AMP
- Ant International also joined the **UCP Payments Technical Council** (September 2, 2026) and the **KYA interoperability collaboration** with Mastercard and Visa — see [Cross-Network Interoperability](#-cross-network-interoperability-kya)

### 📰 Announcements

- [Ant International Launches AMP](https://www.businesswire.com/news/home/20260427209524/en/Ant-International-Launches-Open-Sourced-Agentic-Mobile-Protocol-to-Drive-AI-Commerce) - BusinessWire, April 27, 2026
- [AMP Rolls Out Globally with Wallets and Acquirers](https://www.aol.com/articles/ant-internationals-agentic-mobile-protocol-032600000.html) - September 11, 2026 — Phase I partners plus KYA collaboration with Mastercard and Visa
- [NETS Joins AMP](https://www.ant-intl.com/en/news/detail/nets-and-ant-international-deepen-partnership-to-empower-singapore-businesses-for-a-future-in-agentic-commerce-with-agentic-mobile-protocol/) - Ant International, November 2026 — memorandum of understanding making NETS the first national payment rail to join AMP

<br>

## A2A - Agent2Agent Protocol

> Open standard for AI agent interoperability and communication

**Maintainers:** Agentic AI Foundation (Linux Foundation) — Growth Stage project since August 27, 2026; originally created by Google
**Latest version:** [v1.0.1](https://github.com/a2aproject/A2A/releases) — GitHub publication May 28, 2026, embedded changelog dated May 26; checked December 22, 2026. v1.0.0 was released March 12, 2026. A `v1.1.0-rc` tag (October 29, 2026) exists; no 1.1 release has been published
**Backing:** 150+ organizations; adopted across Google Cloud, AWS, and Microsoft Azure

### What is A2A?

A2A enables AI agents built on different frameworks, by different companies, running on separate servers to discover each other's capabilities and collaborate on tasks—**as agents, not just as tools.**

Think of it as the "common language" that lets a travel planning agent talk to a flight booking agent, a hotel agent, and a car rental agent to coordinate a complete trip.

**Key Concepts:**
- **Agent Card** - A JSON document that agents publish describing who they are, what they can do, and how to communicate with them. It's like a business card for AI agents.
- **Tasks** - The fundamental unit of work. Tasks have a lifecycle (submitted → working → completed/failed) and can be long-running with progress updates.
- **Messages & Parts** - Agents communicate through messages containing different content types: text, files, or structured data.
- **Update Mechanisms** - Three ways to get task updates: polling (simple), streaming (real-time), or push notifications (webhooks for async work).

**A2A vs MCP:** MCP (Model Context Protocol) connects agents to **tools and data**. A2A connects **agents to other agents**. They're complementary—an agent might use MCP to access a database and A2A to delegate work to a specialized agent. As of August 2026 both are hosted by the same body, the [Agentic AI Foundation](#standards-bodies--governance).

### 🆕 v1.0 and the Move to AAIF

- **v1.0 shipped March 12, 2026** — the first stable, production-ready specification. Headline additions: multi-protocol bindings and version negotiation, multi-tenancy, **signed Agent Cards** for cryptographic identity verification, proper OAuth flows for headless agents, and paginated task listing.
- **Joined the Agentic AI Foundation on August 27, 2026** as a Growth Stage project, placing A2A under the same neutral governance as MCP rather than direct Google stewardship.
- Framework support spans LangGraph, CrewAI, Pydantic AI, AG2, and IBM BeeAI; enterprise adopters include ServiceNow, Salesforce, Atlassian, and SAP.

### 🎖️ Official Resources

- [A2A Documentation](https://a2a-protocol.org/latest/) - Protocol overview
- [A2A GitHub](https://github.com/a2aproject/A2A) - Specification and SDKs
- [A2A Specification](https://a2a-protocol.org/latest/specification/) - Technical spec
- [A2A Extensions List](https://a2a-protocol.org/latest/topics/extensions-list/) - Extensions by governance tier and readiness, including the UCP, AP2, and x402 payment extensions

### 🔌 Tools & Plugins

- [A2A Claude Code Plugin](https://github.com/OrcaQubits/agentic-commerce-skills-plugins/tree/main/a2a-multi-agent) - Claude Code plugin for A2A development

### 🐍 Official SDKs

- [Python SDK](https://github.com/a2aproject/a2a-python) - `pip install a2a-sdk`
- [JavaScript SDK](https://github.com/a2aproject/a2a-js) - `npm install @a2a-js/sdk`
- [Go SDK](https://github.com/a2aproject/a2a-go) - `go get github.com/a2aproject/a2a-go`
- [Java SDK](https://github.com/a2aproject/a2a-java) - Maven package
- [.NET SDK](https://github.com/a2aproject/a2a-dotnet) - `dotnet add package A2A`
- [Rust SDK](https://github.com/a2aproject/a2a-rs) - Official A2A Rust SDK

### 💻 Samples & Tools

- [A2A Samples](https://github.com/a2aproject/a2a-samples) - Code samples and demos
- [A2A Inspector](https://github.com/a2aproject/a2a-inspector) - Debugging tool
- [A2A CLI](https://github.com/a2aproject/a2a-cli) - Official command-line client for interacting with A2A agents
- [A2A Technology Compatibility Kit](https://github.com/a2aproject/a2a-tck) - Conformance test suite for implementations across gRPC, JSON-RPC, and HTTP+JSON
- [A2A Integration Test Kit](https://github.com/a2aproject/a2a-itk) - Cross-SDK compatibility tests for the official SDKs

### 📰 Announcements

- [Announcing A2A](https://developers.googleblog.com/en/a2a-a-new-era-of-agent-interoperability/) - Google Developers Blog
- [A2A One-Year Milestone: 150+ Organizations](https://www.linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year) - Linux Foundation, April 2026 — 22K+ GitHub stars, integrated into Azure AI Foundry and AWS Bedrock AgentCore
- [A2A Protocol Ships v1.0](https://a2a-protocol.org/latest/blog/2026/03/12/a2a-protocol-ships-v10-production-ready-standard-for-agent-to-agent-communication/) - March 12, 2026 — first stable release
- [A New Chapter for A2A: Joining the Agentic AI Foundation](https://a2a-protocol.org/latest/blog/2026/08/27/a-new-chapter-for-a2a-joining-the-agentic-ai-foundation/) - August 27, 2026
- [A2A Joins AAIF's Open Agentic Stack](https://aaif.io/blog/a2a-joins-aaif) - AAIF announcement
- [Forbes: Agent2Agent Joins the Agentic AI Foundation Alongside MCP](https://www.forbes.com/sites/janakirammsv/2026/08/19/agent2agent-joins-the-agentic-ai-foundation-alongside-mcp/) - Industry analysis

<br>

## MCP - Model Context Protocol

> Agent-to-tool communication, including optional bindings for commerce protocols

**Maintainers:** Agentic AI Foundation (Linux Foundation), donated by Anthropic December 2025
**Latest version:** `2026-07-28` — [official versioning](https://modelcontextprotocol.io/docs/2026-07-28/learn/versioning) checked December 22, 2026
**Next release:** `2027-03-30` on a six-month cadence — soft freeze January 15, SDK beta February 13, hard freeze February 28, 2027 ([release calendar](https://voting.modelcontextprotocol.io/p/releases/2027-03-30))

### Why MCP belongs in an agentic commerce list

MCP lets agents invoke commerce tools through a common interface. UCP supports REST and MCP, and ACP provides a REST API alongside its MCP binding. Implementing either commerce protocol does **not** require MCP. Choose the binding supported by the integration: see [Google's UCP overview](https://developers.google.com/merchant/ucp) and [ACP's checkout API](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/blob/main/spec/2026-04-17/openapi/openapi.agentic_checkout.yaml).

### 🆕 What Changed in `2026-07-28`

- **Stateless core** — MCP moved from a bidirectional stateful protocol to a request/response model, so servers deploy on serverless and edge infrastructure. This directly affects how you model long-lived checkout sessions.
- **Extensions framework** — a versioned mechanism for adding capabilities without changing the core protocol
- **Tasks extension** — contributed by AWS, adds reliable long-running agent work
- **MCP Apps extension** — interactive UI surfaces
- **Authorization hardening** — the core authorization spec now tracks production OAuth 2.0 and OpenID Connect deployments more closely
- **Formal deprecation policy**

### 🎖️ Official Resources

- [MCP Documentation](https://modelcontextprotocol.io/) - Protocol overview and guides
- [MCP GitHub](https://github.com/modelcontextprotocol) - Specification and SDKs
- [The 2026-07-28 Specification](https://blog.modelcontextprotocol.io/posts/2026-07-28/) - Release announcement
- [AAIF Migration Guide](https://aaif.io/blog/mcp-2026-07-28-whats-changing-and-how-to-migrate) - What's changing and how to migrate
- [MCP Release Cycle](https://modelcontextprotocol.io/community/release-cycle) - Six-month specification cadence with soft and hard freeze rules
- [MCP Extension Support Matrix](https://modelcontextprotocol.io/extensions/client-matrix) - Client and SDK support for Tasks, MCP Apps, and other extensions
- [Anthropic: Donating MCP and Establishing the AAIF](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation) - Governance handover

<br>

## WebMCP - Browser-Native Agent Tools

> Websites expose tools directly to AI agents from the page; the current draft registers them with `window.toolManager`

**Venue:** W3C Web Machine Learning Community Group (incubation — **not** a W3C Standard or on the Standards Track)
**Authors:** Google and Microsoft engineers
**API surface:** `window.toolManager` for registering tools and `document.modelContext` for discovering and running them, in the December 22, 2026 draft. Chrome's origin trial implements the earlier `document.modelContext.registerTool()`
**Spec:** [Draft Community Group Report, December 22, 2026](https://webmachinelearning.github.io/webmcp/) — checked December 22, 2026
**Vendor positions:** Mozilla **positive** (since December 16, 2026); WebKit/Safari **oppose** — see [Vendor Positions](#-vendor-positions-authoritative) before building on this

### What is WebMCP?

WebMCP lets a web page register tools that an AI agent running in the browser can call directly, rather than the agent scraping the DOM or driving a headless browser. For commerce, that means a merchant can expose "search catalog," "add to cart," or "apply discount" as first-class agent-callable tools on their existing storefront — no separate server-side MCP deployment required.

**Key Concepts:**
- **Tool registration** — pages register tools with `window.toolManager.registerTool()`; registration moved there from `document.modelContext` on December 14, 2026, when the API was redesigned as a [generic tool-calling primitive](https://github.com/webmachinelearning/webmcp/blob/main/generalized-tool-calling.md)
- **Declarative form annotations** *(not in the draft specification)* — Chrome documents a declarative API for surfacing existing forms with markup; the specification repository treats it as future exploration in a [separate explainer](https://github.com/webmachinelearning/webmcp/blob/main/declarative-api-explainer.md)
- **Tool annotations** — hints such as `readOnlyHint`, `consequentialHint`, and `untrustedContentHint` tell the agent which tools change state or carry high stakes, which matters for anything that spends money; the agent, not the page, decides how to act on them
- **Browser session auth** — tools run in the user's already-authenticated session

### 🧭 Vendor Positions (authoritative)

Both other engines have **closed** their standards-positions reviews, with opposite outcomes. This is the single most important fact about WebMCP's outlook:

| Engine | Position | Date |
|---|---|---|
| **Mozilla / Firefox** | **Positive** ([standards-positions#1412](https://github.com/mozilla/standards-positions/issues/1412)) | December 16, 2026 (neutral from August 5; reopened November 23) |
| **WebKit / Safari** | **Oppose** ([standards-positions#670](https://github.com/WebKit/standards-positions/issues/670)) | June 11, 2026 |

Mozilla's change followed the redesign it helped shape. Its reviewer called the result "a nice primitive that works well, even if we find the natural language annotations unsuitable for agents due to the increased prompt injection risks."

WebKit's opposition is architectural, not incidental. The issue is labelled with concerns spanning **privacy, security, meaningful user consent, duplication, API design, internationalization, portability, use cases, and venue**. The substance of their argument:

- An agent acting for a user is **assistive technology**, and sites should not be able to detect that a user is relying on one
- If a site's actions are hard for an agent to use, that is a gap in the page's own semantics — the fix belongs in **HTML and ARIA**, the platform's shared layers, not in a parallel agent-facing tool layer
- The proposal designs a solution before establishing what the problem actually is

**Why this matters for commerce:** WebKit's "don't expose that the user is using an agent" invariant runs in the opposite direction from [Web Bot Auth](#web-bot-auth), Visa TAP, and the [KYA framework](#-cross-network-interoperability-kya), all of which exist precisely so merchants *can* identify and verify agents. That is a genuine unresolved tension in the stack, not a detail.

WebKit has not revisited its position since the redesign.

### 📊 Reported Implementation Status

**Chrome origin trial:** [Chrome's documentation](https://developer.chrome.com/docs/ai/webmcp), last updated October 7, documents a trial starting in **Chrome 149** and local testing via `about:flags#enable-webmcp-testing`. The trial has since been extended through **Chrome 166**, approved December 16, 2026; in its [intent to extend](https://groups.google.com/a/chromium.org/g/blink-dev/c/OMJgebyjV8E), Chrome says it plans to ship WebMCP on the new API before 166 while keeping the old API in the trial. An origin trial is not general availability.

**Metadata discrepancy:** checked December 22, the [ChromeStatus API](https://chromestatus.com/api/v0/features/5117755740913664) summary still says `Proposed` and `origintrial: false`, while trial stage `5111811472621568` records the trial from milestone 149 with extensions to 162 and 166. It now records Firefox's view as positive.

The spec repository's [implementation-status.md](https://github.com/webmachinelearning/webmcp/blob/main/implementation-status.md) records, as checked December 22, 2026: an origin trial live in Edge 150; Opera's built-in AI using WebMCP since December 10, 2026; support in Brave's Leo as of Brave 1.102.2, with an expected release of January 5, 2027; ChatGPT Desktop; and Meta Ray-Ban Display web apps listed as forthcoming and off by default. It also points to a [`@w3c/webmcp-polyfill`](https://www.npmjs.com/package/@w3c/webmcp-polyfill) package; version 0.2.2 (December 10) still installs `document.modelContext` registration, which predates the `window.toolManager` redesign. Treat these as repository-reported claims and verify the particular vendor's support before relying on them. Standards positions above describe design assessments, not promises of browser implementation.

**Commerce implementations:** Shopify documented WebMCP tools for reading, updating, and completing checkout in the buyer's session on September 28, 2026, with completion only after buyer confirmation ([changelog](https://shopify.dev/changelog/posts/webmcp-support-for-checkout)). UCP's draft WebMCP transport binding ([#1073](https://github.com/Universal-Commerce-Protocol/ucp/pull/1073)) was moved to the `2027-03-30` milestone on December 14, 2026, with a backport to `2027-01-07` planned; it is not merged.

### ⚠️ Other Caveats

- **API renamed twice.** Registration moved from `navigator.modelContext` to `document.modelContext` in 2026, then to **`window.toolManager`** on December 14, 2026. Chrome's origin trial still implements the `document.modelContext` surface, and tutorials published before August 2026 use `navigator.modelContext`, so check which surface any example targets.
- **Incubation only.** Per Chrome Platform Status, maturity is "Specification being incubated in a Community Group" — not a Working Group, not on the Standards Track.

### 🎖️ Official Resources

- [WebMCP on Chrome for Developers](https://developer.chrome.com/docs/ai/webmcp) - Official Chrome documentation and origin trial details
- [WebMCP Explainer (W3C Community Group)](https://github.com/webmachinelearning/webmcp) - Specification and design discussion
- [WebMCP Draft Specification](https://webmachinelearning.github.io/webmcp/) - Document-level API, conformance requirements, and links to Web Platform Tests; Community Group incubation
- [Generic Tool Calling Explainer](https://github.com/webmachinelearning/webmcp/blob/main/generalized-tool-calling.md) - Design behind the `window.toolManager` redesign, prompted by Mozilla's feedback
- [Implementation Status](https://github.com/webmachinelearning/webmcp/blob/main/implementation-status.md) - Spec repo's own per-browser support claims
- [Chrome Platform Status entry](https://chromestatus.com/feature/5117755740913664) - Maturity and browser signals
- [Chrome Intent to Extend Experiment](https://groups.google.com/a/chromium.org/g/blink-dev/c/OMJgebyjV8E) - Origin trial extension to Chrome 166 and the plan to ship on the new API
- [Mozilla standards position (positive)](https://github.com/mozilla/standards-positions/issues/1412) - Firefox's formal position, changed from neutral on December 16, 2026
- [WebKit standards position (oppose)](https://github.com/WebKit/standards-positions/issues/670) - Safari's formal position and rationale

### 🔌 Tools & Plugins

- [WebMCP Claude Code Plugin](https://github.com/OrcaQubits/agentic-commerce-skills-plugins/tree/main/webmcp-browser-agents) - Claude Code plugin for WebMCP development

<br>

## Web Bot Auth

> Cryptographic client identity for automated HTTP requests

**Originator:** Cloudflare
**Mechanism:** HTTP Message Signatures ([RFC 9421](https://www.rfc-editor.org/rfc/rfc9421.html)) — a signature tagged `web-bot-auth`, a `Signature-Agent` header, and a published key directory; the draft allows RSA, EC, and Ed25519 keys, and its examples use Ed25519
**Standards status:** Active IETF working-group Internet-Draft, [draft-ietf-webbotauth-httpsig-protocol-01](https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/), updated October 29, 2026; still the current revision when checked December 22, 2026. An adopted WG draft, not an RFC

### Why it belongs here

Web Bot Auth answers a question none of the commerce protocols answer on their own: *is this agent who it claims to be?* Rather than IP ranges and spoofable user-agent strings, a bot proves identity per request with a cryptographic signature. It has quietly become the common substrate under several protocols in this list:

- **Visa Trusted Agent Protocol** is built on it
- **Mastercard Agent Pay** incorporates it for agent authentication
- **Shopify** began signing and authenticating agent traffic with it in May 2026 — unsigned agents get the strictest Storefront API rate-limit tier, which makes it a practical prerequisite for agentic storefronts and Hydrogen integrations
- **OpenAI** documents it for certain ChatGPT automated browser requests, with `Signature-Agent: "https://chatgpt.com"` ([Agent Access](https://developers.openai.com/commerce/agent-access))
- **Personal Agent Protocol** 1.0 recommends a Web Bot Auth signature so existing bot defenses can recognize an agent's operator
- **UCP** has tracked Web Bot Auth interoperability in its release planning

Client authentication and purchase authorization are separate: a valid agent signature does not itself prove that a shopper authorized a transaction.

### 🎖️ Official Resources

- [Web Bot Auth](https://www.webbotauth.com/) - Overview and adoption
- [IETF Web Bot Auth Working Group](https://datatracker.ietf.org/wg/webbotauth/about/) - Charter and drafts
- [Web Bot Auth HTTP Signature Draft](https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/) - Adopted working-group draft and revision history
- [Cloudflare web-bot-auth](https://github.com/cloudflare/web-bot-auth) - Reference implementation
- [RFC 9421: HTTP Message Signatures](https://www.rfc-editor.org/rfc/rfc9421.html) - The underlying signature standard
- [Securing Agentic Commerce](https://blog.cloudflare.com/secure-agentic-commerce/) - Cloudflare on Web Bot Auth under Visa and Mastercard protocols

<br>

## Personal Agent Protocol

> How a consumer's personal agent finds a company, identifies itself, and gains account access the customer approves

**Originators:** Sierra and Meta; nicknamed "Poppy"
**Latest version:** 1.0, published November 14, 2026; a 1.1 draft is in progress — [version index](https://github.com/personal-agent-protocol/personal-agent-protocol) checked December 22, 2026
**License:** Apache 2.0
**Governance:** no foundation, steering body, or neutral home is stated in the repository or the announcements

### What is it?

A company publishes `/.well-known/poppy.json`. A personal agent reads it to discover the company, identify itself, open a session, and request account access that the customer approves. The specification builds on the OAuth 2.0 family, MCP, and OpenAPI, and recommends a [Web Bot Auth](#web-bot-auth) signature so the agent's operator can be recognized.

**Relationship to commerce:** it is an identity and delegated-access layer, not a commerce or payment protocol. Its UCP extension leaves cart, checkout, order, catalog search, and payment to UCP for companies that advertise it. UCP's Governing Council minuted on November 13, 2026 that it would explore overlaps between the two "to avoid fragmentation".

**Adoption claims, attributed:** Sierra states that Shopify has enabled the protocol for every merchant and that it is on for users of Meta's Muse; neither Shopify's changelogs nor Meta's Muse pages name it, as read December 22, 2026. The repository lists more than 100 design partners.

### 🎖️ Official Resources

- [Personal Agent Protocol Specification](https://personalagentprotocol.org/docs/1.0/spec) - Discovery, identity, sessions, and delegated account access; version 1.0
- [UCP Extension](https://personalagentprotocol.org/docs/1.0/extensions/ucp) - Hands cart, checkout, order, and payment to UCP for companies that advertise it
- [GitHub Repository](https://github.com/personal-agent-protocol/personal-agent-protocol) - Specification source, version index, and extensions
- [Releasing Poppy](https://sierra.ai/blog/releasing-poppy) - Sierra's announcement of version 1.0, November 13, 2026

<br>

## How They Relate

The table groups related responsibilities; it is not a mandatory execution sequence. Commerce semantics, authorization evidence, client identity, tool access, payment exchange, and settlement can be combined according to the integration. Payment providers and networks supply implementations and rails rather than another required protocol step.

| Protocol | Layer | Purpose | Governance |
|----------|-------|---------|------------|
| **Web Bot Auth / Visa TAP** | Client identity | Authenticate automated requests; identity alone does not authorize a purchase | IETF WG draft / Visa |
| **Personal Agent Protocol** | Delegated access | A personal agent discovers a company and gains customer-approved account access; hands commerce to UCP | Sierra + Meta |
| **MCP** | Tools | Agents reach tools and data; optional UCP and ACP bindings | AAIF (Linux Foundation) |
| **WebMCP** | Browser tools | Pages expose tools to in-browser agents | W3C Community Group (incubation) |
| **A2A** | Communication | Agents discover and talk to each other | AAIF (Linux Foundation) |
| **UCP** | Commerce | End-to-end commerce across shopping, food, and lodging | UCP Governing Council |
| **ACP** | Commerce | Checkout, product feeds, and delegated payment interfaces | OpenAI + Stripe + Meta |
| **AP2** | Authorization evidence | Checkout and Payment mandates, each with open and closed forms | Google repository; FIDO Alliance standards work |
| **Verifiable Intent** | Authorization evidence | Verifiable intent, delegation constraints, and credential verification | Mastercard reference implementation; contributed to FIDO work |
| **MPP** | Payment exchange | HTTP payment authentication with method-specific payment flows | Stripe + Tempo; individual IETF draft |
| **AMP** | Payments | Mobile-first agentic payments via digital wallets (Alipay+) | Ant International |
| **x402** | Payment exchange | HTTP payment negotiation and settlement schemes | x402 Foundation (Linux Foundation) |
| **L402** | Payment exchange / API access | Lightning payments with Macaroon authorization tokens | Lightning Labs |

### Example: Planning a Trip

This is an illustrative composition, not a reference implementation or a guarantee of cross-merchant atomicity.

1. **A2A** - Your personal agent discovers flight, hotel, and car rental agents and coordinates options
2. **AP2** - A trusted surface obtains your authorization for open Checkout and Payment mandates with applicable merchant, item, and payment constraints
3. **Budget enforcement** - For a $700 recurring payment budget, the implementation evaluating the constraint tracks prior presentations and checks each proposed payment against the remaining allowance, as required by the [Payment Mandate specification](https://ap2-protocol.org/ap2/payment_mandate/)
4. **UCP/ACP** - Agents use the commerce interface supported by each merchant to prepare checkout
5. **AP2** - Closed mandates bind the concrete checkout and payment details within the authorized constraints
6. **Result** - Bookings have verifiable authorization records; handling a later booking failure, cancellation, or refund still requires application logic

### UCP vs ACP

Both define commerce interfaces, with different integration surfaces and capabilities:

- **UCP** - Commerce capabilities including identity linking, order management, and AP2 mandate support; Google and Shopify publish implementation guides
- **ACP** - Checkout, feeds, and delegated payment interfaces, including Shared Payment Token flows; OpenAI and Stripe publish integration guides

Merchants wanting maximum reach may implement both — or sit behind an [integration layer](#integration--orchestration-layer) that speaks several protocols at once.

**Version and product distinction:** As checked December 22, 2026, UCP's latest release is `2026-08-25` and ACP's latest published snapshot is `2026-04-17` (beta). OpenAI's shift toward discovery and merchant-controlled checkout is a product-strategy change; it should not be read as removal of ACP's checkout API or exclusive platform support for either protocol. Payment providers increasingly integrate both: PayPal documents ACP for ChatGPT and UCP for Google AI Mode and Gemini.

<br>

## Crypto Payment Rails

### x402

> HTTP 402 payment negotiation and settlement — mostly stablecoins in use, with fiat and Lightning bindings

**Governance:** [x402 Foundation](https://x402.org/) under the Linux Foundation (originated by Coinbase and Cloudflare)
**Latest spec:** [protocol version 2](https://github.com/x402-foundation/x402/blob/main/specs/x402-specification-v2.md), unchanged as of December 22, 2026 — standardized payment headers, CAIP network identifiers, and an extensions mechanism. Five schemes: `exact`, `upto`, `batch-settlement`, `auth-capture`, and `clearing` (added December 12, 2026)

x402 uses HTTP's `402 Payment Required` status code to negotiate payment for a resource and settle it through scheme- and network-specific bindings. In practice most settlement is stablecoins on public chains, but the protocol is not limited to them: AWS Marketplace settles x402 purchases in US dollars on the customer's AWS bill (November 19, 2026), a foundation working group covers card acceptance, and an `exact` binding for Bitcoin Lightning is specified. x402 also serves as a crypto payment rail within AP2 — see the [x402 flow samples](https://github.com/google-agentic-commerce/AP2/tree/main/code/samples) in the AP2 repository.

**Governance timeline:** Coinbase and Cloudflare announced their intent to form the foundation in September 2025. The Linux Foundation announced the x402 Foundation on **April 2, 2026** at MCP Dev Summit North America, and declared its **operational launch on July 14, 2026** with 40 founding member organizations — 17 of them premier members, including Visa, Stripe, and the Solana Foundation. An executive director was appointed on October 1, 2026, and the [members page](https://x402.org/members/) listed 61 organizations on December 22, 2026.

**Adoption evidence:** Transaction counts, active wallets, and verified commercial purchases measure different things. The March 2026 reporting linked below is historical analysis, not a current estimate of organic demand.

- [x402 Documentation](https://docs.x402.org/introduction) - Foundation documentation, SDK support, and migration guides
- [x402 GitHub](https://github.com/x402-foundation/x402) - Canonical specification, SDKs, and examples; `coinbase/x402` is a fork
- [x402 Specification](https://github.com/x402-foundation/x402/tree/main/specs) - Technical spec
- [x402 Payment Schemes](https://docs.x402.org/schemes/overview) - Overview of the exact, upto, batch-settlement, auth-capture, and clearing schemes
- [x402 Upto](https://docs.x402.org/schemes/upto) - Authorize a maximum and settle the actual cost of a request
- [x402 Batch Settlement](https://docs.x402.org/schemes/batch-settlement) - Batch settlement implementation guidance
- [x402 Signed Offers and Receipts](https://docs.x402.org/extensions/offer-receipt) - Signed offer and receipt extension
- [x402 Lightning Exact Scheme](https://github.com/x402-foundation/x402/blob/main/specs/schemes/exact/scheme_exact_lnbtc.md) - Specification of the exact scheme on Bitcoin Lightning; the docs list Lightning as specified but not yet supported by the official SDKs
- [x402 Stellar Exact Scheme](https://github.com/x402-foundation/x402/blob/main/specs/schemes/exact/scheme_exact_stellar.md) - Specification of the exact scheme on Stellar
- [Testing Your x402 Resource](https://docs.x402.org/guides/testing-your-x402-resource) - Checklist for verifying that a resource server refuses invalid payments and settles valid ones exactly once
- [x402 Card Acceptance Working Group](https://github.com/x402-foundation/wg-card-acceptance) - Foundation working group on card payments over x402
- [Coinbase Developer Docs](https://docs.cdp.coinbase.com/x402/welcome) - Coinbase-specific implementation guide
- [Linux Foundation: x402 Foundation Operational Launch](https://www.linuxfoundation.org/press/linux-foundation-announces-operational-launch-of-x402-foundation-to-standardize-internet-native-payments-for-ai-agents-and-applications) - July 14, 2026, 40 founding members
- [Cloudflare: Launching the x402 Foundation](https://blog.cloudflare.com/x402/) - Cloudflare Blog
- [AWS Marketplace: Agentic Payments over x402](https://aws.amazon.com/about-aws/whats-new/2026/11/marketplace-agentic-payments-agentcore/) - November 19, 2026 — agents pay per request in US dollars, settled on the AWS bill with no crypto wallet
- [CoinDesk: Demand Is Just Not There Yet](https://www.coindesk.com/markets/2026/03/11/coinbase-backed-ai-payments-protocol-wants-to-fix-micropayment-but-demand-is-just-not-there-yet) - March 11, 2026 reporting on transaction volume and its measurement limits
- [Solana x402 Guide](https://solana.com/developers/docs/payments/agentic-payments/x402) - Building x402 V2 payments on Solana

### L402

> Macaroons + Lightning Network micropayments for stateless API authentication

**Creator:** Lightning Labs

L402 combines Macaroons (bearer authorization tokens) with Lightning Network micropayments for a stateless, pay-per-request API authentication model, using its own `L402` HTTP authentication scheme. It predates x402. Lightning is no longer specific to it: x402 has specified an `exact` binding for Lightning, MPP has Lightning payment methods, and Lightning Labs' Aperture implements MPP alongside L402 since v0.6.0 (November 2026).

- [L402 Builder's Guide](https://docs.lightning.engineering/the-lightning-network/l402) - Comprehensive documentation
- [L402 Protocol Specification](https://docs.lightning.engineering/the-lightning-network/l402/protocol-specification) - Technical spec
- [L402 GitHub](https://github.com/lightninglabs/L402) - Protocol specification source
- [L402 SDK](https://github.com/lightninglabs/L402sdk) - Lightning Labs client SDK for agents paying L402-protected APIs
- [Aperture](https://github.com/lightninglabs/aperture) - L402 reverse proxy for REST and gRPC APIs, which also implements MPP

### PipRail

> Backendless, self-custody x402 toolkit — TypeScript SDK + MCP server, no facilitator

An open-source x402 implementation with no backend, database, or protocol fee: payments settle directly to the developer's wallet and are verified locally against their own RPC. A single `chain:` parameter spans the major EVM chains plus Solana, TON, Tron, NEAR, Sui, Aptos, Algorand, Stellar, and the XRP Ledger. MIT licensed.

- [PipRail GitHub](https://github.com/piprail/piprail) - Source, chain drivers, and runnable merchant/agent demos
- [@piprail/sdk](https://www.npmjs.com/package/@piprail/sdk) - TypeScript SDK for x402 payments across EVM and non-EVM chains
- [@piprail/mcp](https://www.npmjs.com/package/@piprail/mcp) - MCP server giving an agent a budget-bound wallet to pay x402 URLs
- [PipRail Docs](https://docs.piprail.com) - Chain coverage, the `exact` scheme, and gasless/keyless rails

<br>

## Fiat Payment Rails

EMVCo's draft **Agentic Payments – Framework for Specifications** introduces **Intent Services** for registering and managing consumer-authorized intent through a transaction lifecycle. The [September announcement](https://www.emvco.com/news-publications/emvco-requests-feedback-on-framework-for-secure-interoperable-and-scalable-card-based-agentic-payments/) opened public review; the [December 16 update](https://www.emvco.com/news-publications/from-emv-chip-to-agentic-payments-highlights-from-the-emvco-vancouver-technical-meeting/) reports more than 500 comments and targets publication of a Technical Framework in the first half of 2027. This is standards-development work, not a completed specification or a claim of network deployment.

### 🤝 Cross-Network Interoperability (KYA)

> Ant International + Mastercard + Visa, September 9–10, 2026

Ant International, Mastercard, and Visa announced collaboration on a shared **Know-Your-Agent (KYA)** interoperability framework across their agentic commerce initiatives.

**What it does:** establishes shared principles so common trust signals are recognized across card networks, wallet ecosystems, agent platforms, and marketplaces, while each network keeps its own verification and decisioning. The goal is to cut duplicate agent identity verification and integration cost.

**What it is not:** a merged protocol or a published specification. As of December 22, 2026 no shared specification has been published; this remains an announced collaboration on principles, not a shipped standard.

The announcement cites McKinsey's projection that AI agents could orchestrate **$3–5 trillion** of global consumer commerce by 2030.

- [Ant International, Mastercard and Visa Initiate KYA Collaboration](https://www.businesswire.com/news/home/20260909003891/en/Ant-International-Mastercard-and-Visa-Initiate-Collaboration-on-Know-Your-Agent-Interoperability-to-Scale-Agentic-Commerce) - BusinessWire, September 9, 2026 (primary source)
- [Biometric Update: Making Agentic Protocols Interoperable](https://www.biometricupdate.com/202609/ant-international-visa-mastercard-work-to-make-agentic-protocols-interoperable) - Analysis of the interop challenge

### Visa — Intelligent Commerce

> Trusted Agent Protocol (TAP) — authentication framework for agent-to-network communication

**Initiative:** Visa "Intelligent Commerce" program
**Authentication:** [Web Bot Auth](#web-bot-auth) over HTTP Message Signatures (RFC 9421)
**Announced:** October 14, 2025 with Cloudflare and 12 launch partners (Adyen, Ant International, Checkout.com, Coinbase, CyberSource, Elavon, Fiserv, Microsoft, Nuvei, Shopify, Stripe, Worldpay)
**Status (December 2026):** Agentic Ready expanded to the acceptance side on November 17, 2026, with more than 140 initial participants joining 175+ issuers across 45 markets. Visa describes testing and readiness, not general production availability.

Visa's TAP provides the authentication layer for AI agents to interact with card networks directly, using cryptographic HTTP message signatures. It signs an agent's identity into HTTP request headers so a merchant can cryptographically verify that the agent is legitimate.

- [Intelligent Commerce Developer Program](https://developer.visa.com/docs/visa-intelligent-commerce) - Visa agent commerce program
- [Trusted Agent Protocol (TAP)](https://developer.visa.com/docs/trusted-agent-protocol) - TAP documentation
- [TAP Merchant Specifications](https://developer.visa.com/docs/trusted-agent-protocol/merchant-specifications) - Visa's hosted TAP specification for merchants, covering RFC 9421 signatures and verification
- [TAP GitHub](https://github.com/visa/trusted-agent-protocol) - Sample implementation, with no commits since October 28, 2025; the current specification is on Visa's developer portal
- [Visa Expands Agentic Ready](https://investor.visa.com/news/news-details/2026/CORRECTING-and-REPLACING-Visa-Expands-Agentic-Ready-to-Help-Scale-Trusted-AI-Commerce-Globally/default.aspx) - November 2026 corrected release on acceptance-side readiness, with 140+ participants
- [Visa Launches Validator Node on Tempo](https://investor.visa.com/news/news-details/2026/Visa-Launches-Validator-Node-on-Tempo-Blockchain/default.aspx) - April 14, 2026 — Visa runs validator on Stripe's Tempo chain (TradFi/DeFi crossover)
- **July 2026:** Visa became a premier member of the [x402 Foundation](#x402) at its operational launch
- **September 2026:** Visa joined Mastercard and Ant International on the [KYA interoperability framework](#-cross-network-interoperability-kya)

### Mastercard — Agent Pay

> Agentic Tokens — scoped, time-limited payment credentials for AI agents

Mastercard Agent Pay issues Agentic Tokens: scoped, time-limited credentials that allow agents to initiate payments within defined boundaries. Authentication is built on [Web Bot Auth](#web-bot-auth). Consult the developer documentation for supported integrations and availability; the separate Agent Pay for Machines program is described below.

#### Agent Pay for Machines

**Availability:** Announced June 10, 2026; [developer Early Access announced October 20](https://www.mastercard.com/uz/uz/news-and-trends/press/2026/october/Mastercard-Agent-Pay-for-Machines-in-action.html), with buyer/seller APIs, a toolkit, sandbox, and documentation. Early Access does not establish general availability.

A distinct product for the machine-to-machine end of the spectrum: high-velocity, low-value, and micro-transactions executed programmatically at machine speed. Four capabilities:

- **Credentialing** — every agent receives credentials; can use Verifiable Intent for cross-ecosystem recognition
- **Permissioning** — organizations set authorization rules and spending limits, programmatically enforced
- **Transacting** — verified participants connect across providers for continuous automated commerce
- **Settling** — multi-rail settlement across cards, accounts, and **stablecoins**

Mastercard's launch announcement states compatibility with **x402** and describes participating partners. Compatibility, partner participation, and production availability are separate claims.

- [Agent Pay Developer Docs](https://developer.mastercard.com/mastercard-checkout-solutions/documentation/use-cases/agent-pay/) - Integration documentation
- [Mastercard Launches Agent Pay for Machines](https://investor.mastercard.com/investor-news/investor-news-details/2026/Mastercard-Launches-Agent-Pay-for-Machines-to-Unlock-Super-Fast-Always-On-Payments/default.aspx) - June 10, 2026 — machine-speed micropayments, x402-compatible, multi-rail settlement
- [Mastercard Launches Agent Suite](https://investor.mastercard.com/investor-news/investor-news-details/2026/Mastercard-Launches-Agent-Suite-to-Ready-Enterprises-for-a-New-Era/default.aspx) - January 27, 2026 announcement of an enterprise toolkit targeting Q2 availability; general availability was not confirmed from a Mastercard source as of December 22, 2026
- [Verifiable Intent](https://verifiableintent.dev) - Specification and verification model for authorization and delegation evidence
- [Verifiable Intent GitHub](https://github.com/agent-intent/verifiable-intent) - Draft v0.1 maintained by Mastercard; credential formats, constraints, verification procedures, Python examples, and tests
- [FIDO: AP2 and Verifiable Intent](https://fidoalliance.org/building-the-trust-layer-for-agentic-payments-with-ap2-and-verifiable-intent/) - Contribution to FIDO standards work, distinct from a completed FIDO standard
- [Mastercard and Ant International in Asia Pacific](https://www.ant-intl.com/en/news/detail/mastercard-and-ant-international-advance-trusted-agentic-commerce-in-asia-pacific/) - November 2026 — a live Agent Pay transaction with Verifiable Intent through Antom, and a completed Agent Pay for Machines pilot in Singapore
- **September 2026:** Mastercard joined Visa and Ant International on the [KYA interoperability framework](#-cross-network-interoperability-kya)

### American Express — Agentic Commerce Experiences (ACE)

> Developer kit, intent evidence, scoped credentials, and Agent Purchase Protection

**Launched:** April 14, 2026
**Partners:** OpenAI, Google, Microsoft, PayPal, Stripe + 11 others

Amex ACE combines agent registration, account enablement, intent intelligence, scoped payment credentials, and cart context. The October 13 **Intent Intelligence framework** describes an Intent ID, Proof of Intent Token, and credentials tied to the authorized purchase. Agent Purchase Protection is a separate program whose coverage depends on its terms.

- [Amex Agentic Commerce Hub](https://www.americanexpress.com/en-us/company/agentic-commerce/) - Official Amex page (primary source)
- [Amex Intent Intelligence Framework](https://www.americanexpress.com/en-us/newsroom/technology-innovation/intent-intelligence-framework-agentic-commerce/) - October 13, 2026 explanation of intent evidence and scoped credentials

### PayPal — Agent Ready

> ACP and UCP agent payments for existing PayPal and Braintree merchants

PayPal's Agent Ready provides agent-initiated payment integration for existing merchants through three paths: ACP for ChatGPT, and UCP through Braintree or PayPal for Google AI Mode and Gemini. Store Sync covers catalog integration and is available on request, without a public guide; the Agent Toolkit provides programmatic access. Consult the integration documentation for security and compliance responsibilities.

- [Agentic Commerce Services](https://developer.paypal.com/agentic-commerce-services/about) - Overview of Agent Ready and Store Sync
- [Agent Ready Overview](https://developer.paypal.com/agent-ready/overview) - ACP and UCP integration paths for PayPal and Braintree merchants
- [Agent Toolkit](https://github.com/paypal/agent-toolkit) - PayPal agent API integration via function calling

### Cloudflare — Agents SDK

> Infrastructure SDK with x402 and MPP support

Cloudflare's Agents SDK embeds payment rails directly into the edge infrastructure layer; its payments documentation covers x402 and the Machine Payments Protocol. Cloudflare is also the originator of [Web Bot Auth](#web-bot-auth), the agent-identity layer beneath both Visa TAP and Mastercard Agent Pay.

**Status caveat:** Cloudflare's October 2025 announcement described planned Visa TAP and Mastercard Agent Pay support in the Agents SDK. As of December 22, 2026 the Agents SDK documentation covers x402 and MPP and does not document Visa TAP or Mastercard Agent Pay support; that absence does not establish whether the plans shipped elsewhere.

- [Agents SDK Documentation](https://developers.cloudflare.com/agents/) - Full SDK docs
- [Agentic Payments](https://developers.cloudflare.com/agents/tools/payments/) - x402 and MPP in the Agents SDK
- [x402 Integration](https://developers.cloudflare.com/agents/tools/payments/x402/) - x402 in the Agents SDK
- [Secure Agentic Commerce](https://blog.cloudflare.com/secure-agentic-commerce/) - October 2025 announcement of planned Visa and Mastercard protocol support

<br>

## Integration & Orchestration Layer

> Middleware that speaks several agentic protocols so merchants do not have to pick one

A distinct category emerged in mid-2026: rather than choosing between UCP, ACP, and AP2, enterprise merchants increasingly sit behind an abstraction layer that translates across all of them. This is a direct consequence of the protocol landscape refusing to consolidate.

### Adyen Agentic

> "The universal translator for the next era of commerce" — announced June 16, 2026

A modular API suite letting enterprises sell through conversational AI platforms without rebuilding commerce systems per channel. Three layers:

- **Agentic Feed** — distributes real-time catalog, pricing, and availability data
- **Agentic Cart** — connects existing checkout, tax, fulfillment, and order management to agent platforms
- **Agentic Payments** — authentication, token portability, and risk management for agent-led transactions

The June announcement named UCP, ACP, AP2, and Meta's AI checkout; Adyen's published integration guides, as read December 22, 2026, cover ACP and UCP. Strategic partners include American Express, Mastercard, Visa, and Salesforce; early enterprise merchants include ESW, Scheels, Sezane, and SharkNinja. Limited availability for US enterprise merchants at launch.

- [Adyen Agentic Announcement](https://www.adyen.com/press-and-media/adyen-agentic) - Official press release, June 16, 2026
- [Adyen Agentic Knowledge Hub](https://www.adyen.com/knowledge-hub/adyen-agentic-the-universal-translator-for-the-next-era-of-commerce) - Technical overview
- [Adyen Agentic Documentation](https://docs.adyen.com/online-payments/agentic-commerce) - Integration guides for AI agent APIs over ACP and UCP

### Related

- [PayPal Agent Ready](#paypal--agent-ready) - ACP and UCP agent payments for existing PayPal and Braintree merchants
- [Cloudflare Agents SDK](#cloudflare--agents-sdk) - Edge infrastructure with x402 and MPP support

<br>

## Tools & Plugins

- [Agentic Commerce Claude Plugins](https://github.com/OrcaQubits/agentic-commerce-skills-plugins) - Claude Code plugins for agentic commerce protocol development (UCP, ACP, AP2, MPP, A2A, WebMCP, NLWeb, x402, Visa TAP)

<br>

## Developer Tools

### ✅ Validation & Conformance

- [UCP Playground](https://ucp.dev/latest/specification/shopping/playground/) - Official testing environment
- [UCP Schema Validator](https://github.com/Universal-Commerce-Protocol/ucp-schema) - Official schema and payload validator
- [UCP Conformance Tests](https://github.com/Universal-Commerce-Protocol/conformance) - Official conformance suite
- [A2A Technology Compatibility Kit](https://github.com/a2aproject/a2a-tck) - Official A2A conformance suite
- [`mppx validate`](https://www.npmjs.com/package/mppx) - MPP conformance checker in the official TypeScript SDK
- [Testing Your x402 Resource](https://docs.x402.org/guides/testing-your-x402-resource) - x402 Foundation checklist for resource-server behavior

### 🤖 Agent Development

- [Agent Development Kit (ADK)](https://adk.dev/) - Google's agent framework
- [ADK Python](https://github.com/google/adk-python) - ADK Python SDK
- [ADK Samples](https://github.com/google/adk-recipes) - ADK sample code
- [Awesome ADK Agents](https://github.com/Sri-Krishna-V/awesome-adk-agents) - Curated ADK examples

<br>

## Related Technologies

> MCP and WebMCP now have dedicated sections above — see [MCP](#mcp---model-context-protocol) and [WebMCP](#webmcp---browser-native-agent-tools).

- [NLWeb](https://github.com/nlweb-ai/NLWeb) - Microsoft-originated framework for making any website agent-ready via Schema.org + MCP; low repository activity since mid-2026
- [AGENTS.md](https://agents.md/) - Convention for giving coding agents project context; an AAIF founding project
- [Agent Name Service](https://github.com/agentnameservice/ans-spec) - Linux Foundation specification for DNS-anchored agent naming, registration, and verification; first tagged release `spec-v0.1`, December 14, 2026
- [OAuth 2.0](https://oauth.net/2/) - Authorization framework used by UCP identity linking
- [HTTP Message Signatures (RFC 9421)](https://www.rfc-editor.org/rfc/rfc9421.html) - Signature scheme underlying Visa TAP and Web Bot Auth
- [The 402 (Payment Required) HTTP Status Code](https://datatracker.ietf.org/doc/draft-nottingham-httpbis-402/) - Individual Internet-Draft of October 18, 2026 defining 402 semantics and security considerations relevant to x402, MPP, and L402
- [EIP-3009](https://eips.ethereum.org/EIPS/eip-3009) - Transfer-with-authorization primitive used by some EVM payment implementations; not a universal requirement of MPP

<br>

## Learning Resources

> ⚠️ **Dating caveat for all third-party material below:** the protocols moved fast in 2026. AP2 renamed Cart Mandate to Checkout Mandate, A2A reached v1.0 in March, MCP went stateless in July, UCP shipped breaking changes in August, and WebMCP moved tool registration to `window.toolManager` in December. Material written before mid-2026 is likely to use superseded names and URLs. Prefer the official specs where they disagree. For hands-on implementation, start from the official samples, SDKs, and conformance suites listed in each protocol section.

### 📖 Third-Party Analysis

- [UCP Standards & Protocols Map](https://universalcommerceprotocol.blog/en/standards-schemas-protocols/) - Mapping of schema.org Product, GS1, MCP, A2A, AP2, ACP, Visa Intelligent Commerce, and Mastercard Agent Pay, and how they interlock
- [CSA: AP2 Security Framework](https://cloudsecurityalliance.org/blog/2025/10/06/secure-use-of-the-agent-payments-protocol-ap2-a-framework-for-trustworthy-ai-driven-transactions) - Security framework, written against AP2 v0.1 and its earlier mandate names
- [IBM: What Is A2A](https://www.ibm.com/think/topics/agent2agent-protocol) - A2A explainer, updated November 2026
- [Solo.io: A2A Guide](https://www.solo.io/topics/ai-infrastructure/what-is-a2a) - Infrastructure perspective

### 📰 News Coverage

- [TechCrunch: UCP Launch](https://techcrunch.com/2026/01/11/google-announces-a-new-protocol-to-facilitate-commerce-using-ai-agents/) - UCP announcement
- [SEJ: ACP & UCP for SEO](https://www.searchenginejournal.com/agentic-commerce-what-seos-need-to-consider-acp-ucp/563503/) - SEO considerations

### 🏢 Platform Announcements

#### Google
- [Gemini Enterprise for CX](https://www.googlecloudpresscorner.com/2026-01-11-Google-Cloud-Brings-Shopping-and-Customer-Service-Together-with-Gemini-Enterprise-for-Customer-Experience) - Official press release (Jan 2026)
- [NRF 2026 Remarks](https://blog.google/company-news/inside-google/message-ceo/nrf-2026-remarks/) - Google CEO message on AI platform shift
- [Google UCP Checkout in Canada](https://blog.google/intl/en-ca/products/explore-get-answers/a-new-way-to-shop-introducing-a-more-intuitive-agentic-shopping-experience-for-consumers-and-retailers-in-canada/) - November 4, 2026 rollout for eligible retailers; Merchant Center simplification is described as starting in 2027
- [Tasks in Gemini](https://blog.google/innovation-and-ai/products/gemini-app/tasks-in-gemini-free-new-features/) - November 17, 2026; Gemini purchases through AP2, with UCP described as next
- [UCP Direct Checkout in YouTube Ads](https://blog.google/products-and-platforms/products/shopping/ucp-checkout-expansion/) - December 10, 2026 expansion of UCP-powered checkout across Google surfaces
- [The New Gemini Agent](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/) - December 14, 2026; checkout with Google Pay, with UCP-powered checkout on eligible products described as coming soon

#### OpenAI
- [Powering Product Discovery in ChatGPT](https://openai.com/index/powering-product-discovery-in-chatgpt/) - March 24, 2026 update on discovery and merchant-controlled checkout
- [Businesses in ChatGPT](https://openai.com/index/introducing-businesses-chatgpt/) - November 10, 2026 beta for eligible US businesses, including profiles, product feeds, and Business Agents; a product announcement, not an ACP version change

#### Microsoft
- [Microsoft Agentic AI for Retail](https://news.microsoft.com/source/2026/01/08/microsoft-propels-retail-forward-with-agentic-ai-capabilities-that-power-intelligent-automation-for-every-retail-function/) - Copilot Checkout, Brand Agents, Dynamics 365

#### Anthropic
- [Claude Commerce Agents](https://github.com/anthropics/commerce-agents) - **September 2, 2026** — open Apache-2.0 reference blueprint for shopping agents and merchant-operations agents on Claude. Examples across retail, travel, telecom, and entertainment, plus a `commerce-builder` Claude Code plugin. Notably ships **no payment protocol, no checkout, and no ad layer**: `checkout` renders the cart for the host application to complete, so the model never sees payment details. Explicitly *not maintained and not accepting contributions*.
- [DC360: Anthropic Debuts Claude Features Focused on Agentic Commerce](https://www.digitalcommerce360.com/2026/09/02/anthropic-debuts-claude-features-focused-on-agentic-commerce/) - Launch coverage; early users include Shopify, Visa, Mastercard, Accenture
- [PYMNTS: Anthropic Built the Shopping Brain and Skipped the Wallet](https://www.pymnts.com/news/artificial-intelligence/2026/anthropic-built-the-shopping-brain-and-skipped-the-wallet/) - Analysis of the deliberate payment-layer omission
- [Project Deal: Agent-to-Agent Commerce Experiment](https://www.anthropic.com/features/project-deal) - Marketplace experiment studying how model quality affects negotiation outcomes

#### Shopify
- [Shop MCP](https://shopify.dev/changelog/posts/add-shopping-and-shop-pay-checkout-to-any-agent-with-shop-mcp) - October 13, 2026 announcement of catalog, cart, and Shop Pay checkout access through MCP
- [Spring '26 Edition for Developers](https://www.shopify.com/news/spring-26-edition-dev) - **June 2026** — UCP opens to every developer with no approval gate; agents self-register a profile in the Developer Dashboard and call the public MCP endpoint
- **Web Bot Auth enforcement (May 2026)** — Shopify applies stricter Storefront API rate limits to bots and agents; unsigned traffic gets the strictest tier, so agent operators must sign requests with [Web Bot Auth](#web-bot-auth) to qualify for higher limits. Affects Hydrogen storefronts and Storefront MCP integrations.
- **Agentic Storefronts admin surface** — a dedicated *Sales channels → Agentic* page showing which queries products rank for inside ChatGPT and Microsoft Copilot, sales attributed to AI channels, and product-data recommendations
- [Shopify API Rate Limits](https://shopify.dev/docs/api/usage/limits) - Current limit tiers, including the bot and agent tiers

#### Meta
- [Muse Personal AI Agent](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/) - September 8, 2026 US launch, page updated through December; purchases require user confirmation. The page does not name ACP, UCP, or the Personal Agent Protocol
- [Muse in the UK](https://about.fb.com/news/2026/11/introducing-muse-in-the-uk-a-personal-ai-agent-you-control/) - November 24, 2026 UK launch

#### Amazon
- **Rufus renamed Alexa for Shopping on May 13, 2026** ([Amazon](https://www.aboutamazon.com/news/retail/amazon-rufus)) — a unified assistant across the Shopping app, Amazon.com, and Echo Show. Material written before May 2026 refers to it as "Rufus".
- [Buy for Me](https://www.aboutamazon.com/news/retail/amazon-shopping-app-buy-for-me-brands) - Amazon's agent that purchases items from other brands' sites inside the Amazon Shopping app

<br>

## Market Sizing

Forecasts use different geographies and definitions of agent influence. The links below are research leads, not a comparable market-size series; check each original report's geography, target year, denominator, and methodology before reusing its estimate. The November review did not independently revalidate these forecasts.

- [McKinsey: Up to $5 Trillion in Agentic Commerce Sales by 2030](https://www.digitalcommerce360.com/2025/10/20/mckinsey-forecast-5-trillion-agentic-commerce-sales-2030/) - The global forecast
- [ICSC + McKinsey: $1T US Agentic Sales by 2030](https://www.paymentsdive.com/news/agentic-commerce-us-one-trillion-2030/819490/) - US B2C forecast
- [Forrester: Agentic Payments in B2C Commerce — Where We Are Now](https://www.forrester.com/blogs/agentic-payments-in-b2c-commerce-where-we-are-now/) - Analyst reality check against the forecasts

### 📏 Measured Activity, 2026 Holiday Season

Each figure below is a company reporting its own data; none is a market-wide total, and none was independently audited. They measure different things and should not be compared with each other or with the forecasts above.

| What is measured | Source | Figure |
| --- | --- | --- |
| Clicks from AI services to US retail sites | [Adobe](https://news.adobe.com/news/2026/12/us-cyber-monday-hits-record), December 1, 2026 | Up 91% year on year on Cyber Monday |
| Orders from "AI channels" on one platform | [Shopify](https://www.shopify.com/news/bfcm-data-2026), December 1, 2026 | 6.6 times 2025; unaudited, "AI channels" undefined |
| Agent-placed orders checked out through a commerce protocol rather than store pages | [Forter](https://ai.forter.com/agentic-bfcm), a fraud-prevention vendor, updated daily | 14% in the week of December 14, 2026, on its network |

The Forter figure is the only measurement found of protocol-mediated against browser-driven agent checkout. It supports this list's point that a purchase need not traverse these protocols.

<br>

## Regulatory Landscape

> Distinguish enacted requirements, proposed rules, official guidance, and commentary. The sources below address different jurisdictions and legal questions.

Authorization records can inform disputes, but a protocol's signature or mandate does not by itself determine liability among the agent platform, merchant, payment provider, and consumer.

### European Union
- **High-risk timelines:** The Commission's [AI Omnibus publication](https://digital-strategy.ec.europa.eu/en/news/ai-omnibus-enters-force) reports entry into force on July 27, 2026 and gives **December 2, 2027 for Annex III high-risk systems** and **August 2, 2028 for high-risk systems embedded in regulated products**. Do not conflate them with the Act's other applicability dates
- [EU AI Act Implementation](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai) - Official overview and phased obligations
- [Commission High-Risk Classification Guidance](https://digital-strategy.ec.europa.eu/en/policies/guidelines-ai-high-risk-systems) - Classification depends on intended use and the applicable category; a shopping agent is not automatically high-risk
- [AI Act Service Desk: AI Agents](https://ai-act-service-desk.ec.europa.eu/en/ai-act/faq/how-are-ai-agents-addressed-within-ai-act-0) - Commission FAQ: agents are not a separate category under the AI Act and are covered by its existing definitions
- [Digital Fairness Act Proposal](https://commission.europa.eu/document/download/0575d59f-554f-4a9e-b54b-e6b717175809_en) - Proposed regulation COM(2026) 1100 of November 11, 2026, now before Parliament and Council; Article 26 would set confirmation choices, disclosure of payments for proposing contracts, and identification rules for automated contracting systems, and excludes financial services
- [Revised Product Liability Directive](https://single-market-economy.ec.europa.eu/single-market/goods/free-movement-sectors/liability-defective-products_en) - Applies to products, including software and AI systems, placed on the market after December 8, 2026; it covers defective products, not who bears the cost of an agent's purchase

### United States
- [NY DFS: Request for Information on Consumer-Facing Agentic AI](https://www.dfs.ny.gov/industry-guidance/industry-letters/il20261203-Request-for-Information-Regarding-Consumer-Facing-Agentic-AI) - December 3, 2026 request for information, not a rule; responses requested by February 16, 2027
- [CFPB Personal Financial Data Rights Reconsideration](https://www.consumerfinance.gov/rules-policy/rules-under-development/personal-financial-data-rights-reconsideration/) - August 22, 2025 advance notice under Dodd-Frank Section 1033, including questions about consumer representatives; this is not an agent-specific Regulation E rule or a resolution of payment-error liability

### ⚖️ Case Law: *Amazon v. Perplexity*

Amazon's amended complaint brings three claims against Perplexity's Comet agent: the federal Computer Fraud and Abuse Act (CFAA), California's equivalent statute (CDAFA), and tortious interference with contract.

**Ninth Circuit, August 4, 2026:** The court **vacated the preliminary injunction and remanded** ([opinion](https://cdn.ca9.uscourts.gov/datastore/opinions/2026/08/04/26-1444.pdf); reported at 184 F.4th 1083). On that record, it treated the user as accessing Amazon with Comet's assistance and found Amazon had not established the CFAA access element against Perplexity. Routing through the user's computer was material to the analysis. Rehearing en banc was [denied on September 10, 2026](https://www.courthousenews.com/wp-content/uploads/2026/09/amazon-perplexity-no-rehearing.pdf).

**District court, November 30, 2026:** On the motion to dismiss the amended complaint, the court ([order](https://www.govinfo.gov/app/details/USCOURTS-cand-3_25-cv-09514/USCOURTS-cand-3_25-cv-09514-2)) dismissed the CFAA claim as it rests on the Comet desktop browser and on use by Perplexity employees, but let it proceed for **Comet for iOS**, where Amazon alleges Perplexity's own servers connect to Amazon with the user's session. The CDAFA and tortious-interference claims also proceed, and the stay of discovery was vacated.

**What it does *not* settle:**
- These are preliminary-injunction and pleading-stage rulings; no liability has been found and the merits are unresolved
- The iOS ruling shows that **direct server-to-server** access can land differently from routing through the user's device, but only as a plausibility finding on Amazon's allegations

**Architectural inference:** Request routing and the user's role may matter to a similar analysis. The rulings did not adjudicate WebMCP, categorically authorize browser-resident agents, or resolve the legality of server-to-server commerce integrations.

- [Cooley: Ninth Circuit Rules on AI Agent Access Under the CFAA](https://www.cooley.com/news/insight/2026/2026-08-06-ninth-circuit-rules-on-ai-agent-access-to-third-party-websites-under-cfaa) - Legal analysis of the appellate holding
- [Jones Day: Authorized by the User, Blocked by the Platform](https://www.jonesday.com/en/insights/2026/05/authorized-by-the-user-blocked-by-the-platform-testing-the-legal-limits-of-ai-agents) - The underlying legal question

### United Kingdom
- [FCA: Our Approach to Agentic AI](https://www.fca.org.uk/firms/innovation/ai-approach/agentic-ai) - First published November 24, 2026, updated December 4; firms should consider whether to accept payments instructed by an AI agent, and calling oneself a technology provider does not remove the need for authorization. Applies existing rules rather than new ones
- [FCA: Personal AI Agents Good Practice](https://www.fca.org.uk/publications/good-and-poor-practice/personal-ai-agents) - November 30, 2026 examples of good practice and areas for improvement
- [CMA: Complying With Consumer Law When Using AI Agents](https://www.gov.uk/government/publications/complying-with-consumer-law-when-using-ai-agents) - March 9, 2026 guidance for businesses that deploy agents; updated October 30 only to note the regulators' joint statement on agentic AI
- [UK ICO: Agentic Commerce Report](https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2026/01/ai-ll-get-that/) - Tech Futures report on AI shopping agents and data protection

### Asia-Pacific
- [RBA: Agentic Commerce Payments](https://www.rba.gov.au/payments-and-infrastructure/regulatory-reviews/review-of-payments-system-regulation-2026/issues-prioritisation/agentic-commerce-payments.html) - Reserve Bank of Australia, December 9, 2026: formal regulation is premature, but protocols that allow only a single network's credential may reinforce barriers to competition; expects interoperable protocols
- [HKMA: Project SAGE](https://www.hkma.gov.hk/eng/news-and-media/press-releases/2026/11/20261102-4/) - Hong Kong Monetary Authority, November 2, 2026 programme covering agent identity, Know Your Agent practices, and interoperability standards

### Analysis
- [Center for Data Innovation: Regulation Meant for Humans Will Slow It Down](https://datainnovation.org/2026/03/agentic-commerce-is-coming-but-regulation-meant-for-humans-will-slow-it-down/) - Policy critique

<br>

## Community Resources

### 📚 Awesome Lists

- [Awesome Agentic Patterns](https://github.com/nibzard/awesome-agentic-patterns) - Agentic AI patterns
- [Awesome Agent Payments Protocol](https://github.com/unnamedaiagent/awesome-agent-payments-protocol) - Curated AP2, A2A, and x402 resources

### 🌐 Community Sites

- [Universal Commerce Protocol Blog](https://universalcommerceprotocol.blog/en/) - Bilingual (FR/EN) editorial hub on UCP, Shopify MCP, schema.org, and merchant readiness
- [A2A Protocol Community](https://a2aprotocol.ai/) - A2A guides and tutorials; older posts predate A2A v1.0
- [Agent2Agent Info](https://agent2agent.info/) - A2A code examples
- [ACP Ready Directory](https://www.acpready.com/) - ACP-ready platforms and providers directory

### 📊 Trackers & State-of-the-Market

- [UCP Checker Blog](https://ucpchecker.com/blog/) - Monthly "State of Agentic Commerce" reports with third-party crawler data on UCP adoption
- [agenticplug Protocol Tracker](https://agenticplug.ai/current-state-of-agentic-commerce) - Cross-protocol status and version tracker

### 📬 Newsletters

- [Agentic Commerce Frontier](https://agentcommerce.substack.com/) - Weekly agentic commerce newsletter

### 💬 Discussions

- [UCP GitHub Discussions](https://github.com/Universal-Commerce-Protocol/ucp/discussions)
- [ACP GitHub Discussions](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol/discussions)
- [A2A GitHub Discussions](https://github.com/a2aproject/A2A/discussions)

<br>

## Adopters & Partners

Maintainers, foundation members, endorsers, and production implementers have different roles. Use the primary sources below for the named relationship and publication date; membership or endorsement alone does not establish an operational integration.

| Project or initiative | Primary source | What it establishes |
| --- | --- | --- |
| UCP | [Official announcements](https://ucp.dev/documentation/announcements/) | Dated governing and domain-council announcements; consult each notice for its roster |
| ACP | [Lead maintainers](https://raw.githubusercontent.com/agentic-commerce-protocol/agentic-commerce-protocol/7fdd78df677a94dce04c770644b0fbbb1401272b/MAINTAINERS.md) | OpenAI, Stripe, and Meta at the pinned revision; not a list of downstream adopters |
| AP2 | [Official documentation](https://ap2-protocol.org/) and [FIDO standards work](https://fidoalliance.org/building-the-trust-layer-for-agentic-payments-with-ap2-and-verifiable-intent/) | Protocol ecosystem and contribution to standardization; implementation support must be checked separately |
| Personal Agent Protocol | [Repository](https://github.com/personal-agent-protocol/personal-agent-protocol) | Specification and a design-partner list; deployment claims are Sierra's own |
| A2A | [Linux Foundation one-year update](https://www.linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year) | Dated April 2026 ecosystem report |
| AAIF | [Foundation website](https://aaif.io/) | Foundation projects and membership, distinct from commerce protocol adoption |
| x402 Foundation | [Operational launch announcement](https://www.linuxfoundation.org/press/linux-foundation-announces-operational-launch-of-x402-foundation-to-standardize-internet-native-payments-for-ai-agents-and-applications) | Founding membership as announced July 14, 2026 |
| Cross-network KYA | [Joint announcement](https://www.businesswire.com/news/home/20260909003891/en/Ant-International-Mastercard-and-Visa-Initiate-Collaboration-on-Know-Your-Agent-Interoperability-to-Scale-Agentic-Commerce) | Ant International, Mastercard, and Visa's September 2026 collaboration announcement |
| Banking principles | [Building Trust in Agentic Commerce](https://newsroom.bankofamerica.com/content/newsroom/press-releases/2026/09/global-banks-collaborate-on-principles-for-trusted-agentic-comme) | Six banks' September 22, 2026 industry principles; not a certification of protocol support |

See [Platform Announcements](#-platform-announcements) for dated product developments and the individual protocol sections for implementation resources.

---

## Contributing

Please read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request.

**The scope test:** does an entry help someone *understand or implement a protocol*, or does it *offer them a service that uses one*? The first belongs here; the second does not, however good the service.

- ✅ Specifications, official SDKs and docs, governance bodies, conformance tools, vendor-neutral analysis
- ✅ **Corrections** — outdated versions, renamed concepts, dead links, claims that stopped being true. Reviewed fastest
- ❌ Products, hosted services, and paid APIs built on these protocols
- ❌ New sections created to house your own entry

If you are affiliated with something you submit, say so in the pull request.

<br>

## License

This compilation is provided under the [MIT License](./LICENSE).

Linked specifications and implementations have their own licenses; consult each project's license and applicable standards-body terms.
