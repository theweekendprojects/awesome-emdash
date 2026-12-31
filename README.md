# Awesome EmDash [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of plugins, themes, and resources for [EmDash](https://emdashcms.com) — the Astro-native, Cloudflare-friendly CMS.

EmDash has two extension surfaces (auth providers and native/standard plugins) and a growing community shipping things on top of both. This list collects what's out there so you don't have to rebuild it.

**Note:** There are several community-maintained EmDash Awesome Lists. See [Other EmDash Awesome Lists](#other-emdash-awesome-lists) below for related collections.

Contributions welcome — see [Contributing](#contributing). Adding your own plugin is one PR.

## Contents

- [Official](#official)
- [Plugins](#plugins)
  - [Email & transactional delivery](#email--transactional-delivery)
  - [Auth](#auth)
  - [Commerce & payments](#commerce--payments)
  - [Events](#events)
  - [Analytics](#analytics)
  - [SEO & metadata](#seo--metadata)
  - [Content blocks & field widgets](#content-blocks--field-widgets)
  - [Content import & sync](#content-import--sync)
  - [Engagement](#engagement)
  - [Forms & contact](#forms--contact)
  - [Security & bot protection](#security--bot-protection)
  - [Privacy & consent](#privacy--consent)
  - [AI & agents](#ai--agents)
  - [Domain-specific](#domain-specific)
  - [Utility & ops](#utility--ops)
- [Themes & starters](#themes--starters)
- [Resources](#resources)
- [Contributing](#contributing)

## Official

- [EmDash](https://github.com/emdash-cms/emdash) — The CMS itself.
- [Documentation](https://docs.emdashcms.com) — Official docs (also available as an MCP server at `https://docs.emdashcms.com/mcp`).
- [Discussions](https://github.com/emdash-cms/emdash/discussions) — Feature requests, Q&A, and the "Show and tell" plugin showcase.

## Plugins

> Community-built unless noted. Not an endorsement — check each plugin's license, maintenance status, and requested permissions before installing.

### Email & transactional delivery

The busiest category — each implements EmDash's `email:deliver` / `email:provide` pipeline.

- [emdash-smtp](https://github.com/masonjames/emdash-smtp) — Full-parity SMTP + transactional email; the widely-used one. [`npm`](https://www.npmjs.com/package/emdash-smtp)
- [emdash-resend](https://github.com/bison-digital/emdash-resend) — Resend provider. [`npm`](https://www.npmjs.com/package/emdash-resend)
- [emdash-plugin-resend](https://github.com/maikunari/emdash-plugin-resend) — Resend provider (a separate implementation). [`npm`](https://www.npmjs.com/package/emdash-plugin-resend)
- [emdash-aws-ses](https://github.com/ab6162/emdash-aws-ses) — Amazon SES transport. [`npm`](https://www.npmjs.com/package/emdash-aws-ses)
- [emdash-plugin-postmark](https://github.com/drudge/emdash-plugin-postmark) — Postmark with delivery log, webhook tracking, sender pickers. [`npm`](https://www.npmjs.com/package/emdash-plugin-postmark)
- [emdash-plugin-anymail](https://github.com/nexed-tech/emdash-plugin-anymail) — One plugin, any HTTP provider (Resend, Maileroo, Mailgun, Postmark); no SMTP, just fetch. [`npm`](https://www.npmjs.com/package/emdash-plugin-anymail)
- [compass-mail](https://github.com/ecropolis/emdash-plugin-compass-mail) — SendGrid or Resend transport. [`npm`](https://www.npmjs.com/package/@ecropolis/emdash-plugin-compass-mail)
- [forward-email](https://github.com/numoteq/emdash-plugins) — Forward Email transport. [`npm`](https://www.npmjs.com/package/@numoteq/emdash-plugin-forward-email)
- [lettermint](https://github.com/jdevalk/emdash-plugin-lettermint) — Lettermint provider. [`npm`](https://www.npmjs.com/package/@jdevalk/emdash-plugin-lettermint)
- [larksuite-email](https://github.com/MAV3Ndev/emdash-larksuite-email) — LarkSuite Mail transport. [`npm`](https://www.npmjs.com/package/@mav3ndev/emdash-larksuite-email)
- [jetemail](https://github.com/jetemail/jetemail-emdash) — JetEmail provider. [`npm`](https://www.npmjs.com/package/@jetemail/emdash)
- [@dullaz/email](https://github.com/Dullaz/emdash-email) — Email transport with a pluggable provider abstraction (Cloudflare first). [`npm`](https://www.npmjs.com/package/@dullaz/email)
- [emdash-plugin-cloudflare-email](https://www.emdashbits.com/plugins/emdash-plugin-cloudflare-email) — EmDash CMS email-provider plugin that delivers via the native Cloudflare Email Sending Workers binding. No API token required.
- [emdash-inbox](https://www.emdashbits.com/plugins/emdash-inbox) — Inbox-by-Google-style mailbox UI for EmDash CMS, with Cloudflare Email Service transport built in.

### Auth

- [emdash-better-auth](https://github.com/theweekendprojects/emdash-better-auth) — Email/password + social (Google, GitHub) auth via [Better Auth](https://better-auth.com), with prebuilt sign-in/sign-up pages, email verification, and an admin settings page. [`npm`](https://www.npmjs.com/package/emdash-better-auth)

### Commerce & payments

- [DashCommerce](https://github.com/emdashCommerce/dashcommerce) — Full WooCommerce-equivalent commerce plugin. [`npm`](https://www.npmjs.com/package/@dashcommerce/core)
- [@dullaz/commerce](https://github.com/Dullaz/emdash-commerce) — Products, inventory, orders, checkout, pluggable payment providers. [`npm`](https://www.npmjs.com/package/@dullaz/commerce)
- [emdash-mika](https://github.com/bnomei/emdash-mika) — Agent-ready commerce primitives for content-led storefronts. [`npm`](https://www.npmjs.com/package/@bnomei/emdash-mika)
- [emdash-plugin-plandalf](https://github.com/plandalf/emdash-plugin-plandalf) — Editor blocks for a Plandalf buy button, inline checkout or countdown timer. Needs a Plandalf account.
- [Tender](https://github.com/foreztgump/tender) — Payments layer with Stripe & Square providers, webhooks, refunds, subscriptions (`@tenderpay/*`). [`npm`](https://www.npmjs.com/package/@tenderpay/core)
- [DinkusKit](https://github.com/dinkuskit) — A kit of commerce plugins (commerce, bundles, coupons, inventory, Stripe-first payments) plus a section-blocks plugin and Astro store/services/marketing templates. Under construction; packages will ship as `@dinkuskit/*`.
- [emdash-restrict-with-stripe](https://www.emdashbits.com/plugins/emdash-restrict-with-stripe) — Restrict content and sell access with Stripe. The first membership plugin for EmDash CMS.
- [otta.sh](https://github.com/UrumiAI/otta.sh) — Open-source commerce layer for EmDash — WooCommerce-equivalent with a Node/Hono + Postgres commerce service for catalog, inventory, cart, checkout, orders, customers, payments, tax, shipping, and discounts.

### Events

- [Dateline](https://github.com/foreztgump/dateline-events-plugin) — Events, venues, organizers, calendar feeds (JSON + iCal), schema.org JSON-LD, importer, and free RSVP (`@dateline/*`). [`npm`](https://www.npmjs.com/package/@dateline/core)

### Analytics

- [@eisbachcode.de/analytics](https://github.com/danielmlr/emdash-analytics) — Cloudflare Web Analytics widget + per-entry views + 4 MCP tools. [`npm`](https://www.npmjs.com/package/@eisbachcode/emdash-plugin-analytics)
- [@plukio/emdash-analytics](https://www.npmjs.com/package/@plukio/emdash-analytics) — First-party analytics events routed to PostHog and GA4. [`npm`](https://www.npmjs.com/package/@plukio/emdash-analytics)
- [em-analytics-hub](https://github.com/facuzarate04/em-analytics-hub) — Portable, privacy-first analytics hub (pageviews, UTM, custom events). [`npm`](https://www.npmjs.com/package/em-analytics-hub)
- [em-content-insights](https://github.com/facuzarate04/em-content-insights) — Privacy-first per-post analytics (views, read rate, time on page, referrers). [`npm`](https://www.npmjs.com/package/em-content-insights)
- [emdash-plugin-openanalytics](https://github.com/BlackSwampAI/emdash-plugin-openanalytics) — OpenAnalytics plugin. [`npm`](https://www.npmjs.com/package/emdash-plugin-openanalytics)
- [emdash-umami-analytics](https://github.com/shane.bsky.shas.am/emdash-umami-analytics) — Umami Analytics plugin. [`npm`](https://www.npmjs.com/package/@shane.bsky.shas.am/emdash-umami-analytics)

### SEO & metadata

- [aexeo-emdash](https://github.com/schiste/Aexeo/tree/main/packages/aexeo-emdash) — Aexeo SEO/GEO content evaluator (WASM, Cloudflare). [`npm`](https://www.npmjs.com/package/@aeptus/aexeo-emdash)
- [emdash-taki](https://github.com/bnomei/emdash-taki) — Waterfall head renderer + dynamic head/metadata helpers (OpenGraph, JSON-LD, Turnstile). [`npm`](https://www.npmjs.com/package/@bnomei/emdash-taki)
- [emdash-plugin-indexnow](https://github.com/tagperfect/emdash-plugin-indexnow) — Sends URLs to IndexNow on publish, update, unpublish and delete, with per-locale URL rules, a submission log and a dashboard widget. [`npm`](https://www.npmjs.com/package/@tagperfect/emdash-plugin-indexnow)
- [emdash-plugin-seo](https://github.com/jdevalk/emdash-plugin-seo) — Comprehensive SEO via the `page:metadata` hook: meta tags, Open Graph, Twitter Cards, canonical URLs, JSON-LD schema graph, hreflang, breadcrumbs, llms.txt, IndexNow, and a fuzzy-redirects admin tool.
- [emdash-seo-core](https://github.com/masonjames/emdash-seo-core) — SEO core utilities and helpers. [`npm`](https://www.npmjs.com/package/@masonjames/emdash-seo-core)
- [emdash-auto-meta](https://github.com/marcusbellamyshaw-cell/emdash-auto-meta) — Lets AI agents assign taxonomy terms and set SEO metadata via `content:afterSave`. [`npm`](https://www.npmjs.com/package/emdash-auto-meta)
- [emdash-plugin-seo-analyzer](https://www.emdashbits.com/plugins/emdash-plugin-seo-analyzer) — SEO analysis and optimization plugin for EmDash CMS — free Yoast alternative with AI-powered suggestions

### Content blocks & field widgets

- [emdash-plugin-puck](https://github.com/markoinla/emdash-plugin-puck) — Puck visual editor as a field widget — edit a JSON field as a page layout. [`npm`](https://www.npmjs.com/package/emdash-plugin-puck)
- [emdash-plugin-media-gallery](https://github.com/gg3orgiev/emdash-plugin-media-gallery) — Multi-image gallery field: ordered arrays, per-item metadata, primary flag, media search. [`npm`](https://www.npmjs.com/package/emdash-plugin-media-gallery)
- [featured-image-studio](https://github.com/devondragon/emdash-plugins) — Featured-image picker with Unsplash stock search. [`npm`](https://www.npmjs.com/package/@devondragon/emdash-plugin-featured-image-studio)
- [emdash-plugin-highlightjs](https://github.com/adrianoamalfi/emdash-plugin-highlightjs) — Syntax highlighting via Highlight.js — themes, dark/light, copy button. [`npm`](https://www.npmjs.com/package/emdash-plugin-highlightjs)
- [emdash-plugin-modern-images](https://github.com/adrianoamalfi/emdash-plugin-modern-images) — Converts images to WebP/AVIF with responsive srcset and LCP preload. [`npm`](https://www.npmjs.com/package/emdash-plugin-modern-images)
- [tabler-icons](https://github.com/wenke-studio/emdash-plugin-tabler-icons) — Tabler Icons Portable Text block. [`npm`](https://www.npmjs.com/package/@wenke.studio/emdash-plugin-tabler-icons)
- [@plugdash/callout](https://github.com/plugdash/plugdash) — Callout / admonition blocks. [`npm`](https://www.npmjs.com/package/@plugdash/callout)
- [emdash-plugin-stl-viewer](https://github.com/ebootheee/emdash-plugin-stl-viewer) — Embed interactive 3D previews of STL / 3MF files in Portable Text. [`npm`](https://www.npmjs.com/package/emdash-plugin-stl-viewer)
- [members-block](https://www.npmjs.com/package/@han-x/members-block) — Member-card grid block with per-member accent colors + Astro renderer. [`npm`](https://www.npmjs.com/package/@han-x/members-block)
- [emdash-blocks](https://github.com/bnomei/emdash-blocks) — JSON block-list field widget with normalized block props and visibility state. [`npm`](https://www.npmjs.com/package/@bnomei/emdash-blocks)
- [emdash-fields](https://github.com/bnomei/emdash-fields) — Structured JSON fields (object, structure, link, choices editors). [`npm`](https://www.npmjs.com/package/@bnomei/emdash-fields)
- [emdash-bento](https://github.com/bnomei/emdash-bento) — Bento grid field widget for JSON fields. [`npm`](https://www.npmjs.com/package/@bnomei/emdash-bento)


### Content import & sync

- [@emdash-notion/sync](https://github.com/kjfsm/emdash-notion) — Sync Notion pages into EmDash as Portable Text via webhooks (ships `@emdash-notion/blocks` for Notion-style rendering). [`npm`](https://www.npmjs.com/package/@emdash-notion/sync)
- [emdash-rss-aggregator](https://github.com/emdash-cms/emdash-rss-aggregator) — RSS/Atom feed aggregator — import feed items as first-class content. [`npm`](https://www.npmjs.com/package/@dawod/emdash-rss-aggregator)
- [video-to-recipe](https://github.com/peristyle-io/video-to-recipe) — Import TikTok / Instagram posts as recipe drafts, built out with Gemini. [`npm`](https://www.npmjs.com/package/@peristyle/emdash-plugin-video-to-recipe)

### Engagement

- [emdash-social-sharing](https://github.com/masonjames/emdash-social-sharing) — Privacy-light social sharing controls for content and themes. [`npm`](https://www.npmjs.com/package/emdash-social-sharing)
- [social-share](https://github.com/drateberry/emdash-plugin-social-share) — Auto-post published posts to Bluesky, Mastodon, and X. [`npm`](https://www.npmjs.com/package/@drateberry/emdash-plugin-social-share)
- [emdash-plugin-bluesky](https://github.com/david-macias/emdash-plugin-bluesky) — Show a live Bluesky feed or a single Bluesky post on an EmDash site. Native plugin, no API key. [`npm`](https://www.npmjs.com/package/emdash-plugin-bluesky)
- [@plugdash/heartpost](https://github.com/plugdash/plugdash) — Like button — readers heart your content. [`npm`](https://www.npmjs.com/package/@plugdash/heartpost)
- [@plugdash/sharepost](https://github.com/plugdash/plugdash) — Share buttons (Twitter/X, LinkedIn, WhatsApp, Bluesky, email) with no heavy JS. [`npm`](https://www.npmjs.com/package/@plugdash/sharepost)
- [@plugdash/engage](https://github.com/plugdash/plugdash) — Heart + share + copy engagement bundle. [`npm`](https://www.npmjs.com/package/@plugdash/engage)
- [emdash-rating](https://www.npmjs.com/package/emdash-rating) — 1–5 star ratings with live averages and an admin dashboard. [`npm`](https://www.npmjs.com/package/emdash-rating)
- [emdash-to-buffer-plugin](https://www.emdashbits.com/plugins/emdash-to-buffer-plugin) — Send EmDash blog posts to Buffer

### Forms & contact

- [compass-forms](https://github.com/ecropolis/emdash-plugin-compass-forms) — Editor-composable form block with stored submissions, email notify, spam basics. [`npm`](https://www.npmjs.com/package/@ecropolis/emdash-plugin-compass-forms)
- [contact-inbox](https://github.com/MAV3Ndev/emdash-contact-inbox) — Contact form inbox with Turnstile. [`npm`](https://www.npmjs.com/package/@mav3ndev/emdash-contact-inbox)
- [emdash-plugin-contact-form](https://www.npmjs.com/package/emdash-plugin-contact-form) — Contact-form submissions store — public submit endpoint, Block Kit admin, dashboard widget, no build step. [`npm`](https://www.npmjs.com/package/emdash-plugin-contact-form)

### Security & bot protection

- [@dullaz/captcha](https://github.com/Dullaz/emdash-captcha) — CAPTCHA (Cloudflare Turnstile first) with pluggable providers; server-side token verification. [`npm`](https://www.npmjs.com/package/@dullaz/captcha)
- [RankShield](https://github.com/seo-elite-agency/rankshield-emdash) — Behavioral threat defense based on hardware fingerprinting rather than IP blocking. [`npm`](https://www.npmjs.com/package/@rankshield/emdash-security)

### Privacy & consent

- [emdash-plugin-cookie-consent](https://github.com/adrianoamalfi/emdash-plugin-cookie-consent) — Customizable cookie consent banner with category opt-in, theming, admin panel. [`npm`](https://www.npmjs.com/package/emdash-plugin-cookie-consent)

### AI & agents

- [emdash-ai-search](https://github.com/theweekendprojects/emdash-ai-search) — AI search + chat for EmDash CMS powered by Cloudflare AI Search — grounded chat answers with citations,Cmd/Ctrl+K search, seconds-to-index. [`npm`](https://www.npmjs.com/package/emdash-ai-search)
- [InjectAI](https://github.com/muzammildafedar/emdash-injectai) — AI chatbot powered by your own content — RAG chat, file uploads, quiz/module generation. [`npm`](https://www.npmjs.com/package/@injectailabs/emdash-injectai)
- [emdash-akari](https://github.com/bnomei/emdash-akari) — Agent-focused discovery CLI — resolve content targets and query nested JSON beyond MCP search. [`npm`](https://www.npmjs.com/package/@bnomei/emdash-akari)
- [emdash-inbox](https://github.com/proverbiallemon/emdash-inbox) — Inbox-by-Google-style mailbox UI for EmDash CMS, with Cloudflare Email Service transport built in. [`npm`](https://www.npmjs.com/package/emdash-inbox)
- [emdash-tracking-scripts](https://github.com/ShaneMuir/emdash-tracking-scripts) — GTM/GA4/Lead Forensics injection via `page:fragments` hook. Native (trusted-only) plugin. [`npm`](https://www.npmjs.com/package/@shanemuir/emdash-tracking-scripts)
- [emdash-plugin-slack](https://www.npmjs.com/package/emdash-plugin-slack) — Slack notifications when content is published. [`npm`](https://www.npmjs.com/package/emdash-plugin-slack)
- [emdash-claude-plugin](https://www.emdashbits.com/plugins/emdash-claude-plugin) — Claude Code plugin for EmDash CMS — skills and investigation agents for building Astro + Cloudflare sites
- [freeform](https://emdashcms.org/plugins/freeform) — Forms plugin with drag-and-drop builder, submissions store, and email notifications. [`emdashcms.org`](https://emdashcms.org/plugins/freeform)
- [emdash-plugin-bulk-upload](https://emdashcms.org/plugins/emdash-plugin-bulk-upload) — Bulk upload admin page: drag-and-drop queue creates draft entries. [`emdashcms.org`](https://emdashcms.org/plugins/emdash-plugin-bulk-upload)

### Domain-specific

- [recipes](https://www.npmjs.com/package/@peristyle/emdash-plugin-recipes) — Recipe fields, components, and timers for food blogs. [`npm`](https://www.npmjs.com/package/@peristyle/emdash-plugin-recipes)
- [grocery-cart-widget](https://www.npmjs.com/package/@peristyle/grocery-cart-widget) — Chat, recipe search, one-click ingredient ordering (Kroger/Walmart) for food blogs. [`npm`](https://www.npmjs.com/package/@peristyle/grocery-cart-widget)
- [bible](https://github.com/midvash/bible-emdash-plugin) — Auto-detect Bible references and render verse tooltips on hover. [`npm`](https://www.npmjs.com/package/@midvash/emdash-plugin-bible)
- [conference-badge-generator](https://github.com/kgittyup/conference-badge-generator) — Public `/badge` page where visitors build a shareable 1080×1080 conference badge with in-browser AI. [`npm`](https://www.npmjs.com/package/conference-badge-generator)
- [star-lite-docs](https://github.com/gruntlord5/star-lite-docs) — Starlight-style documentation theme (Astro integration + plugin in one). [`npm`](https://www.npmjs.com/package/star-lite-docs)
- [emdashlearn](https://www.emdashbits.com/plugins/emdashlearn) — Open source LMS plugin for emdash CMS — courses, progress, and learning on the edge
- [emdash-lms](https://www.emdashbits.com/plugins/emdash-lms) — EmDash LMS — Subscriptions & Memberships plugin for EmDash CMS
- [emdash-classic-theme](https://github.com/marks-zyz/emdash-classic-theme) — Admin theme that makes EmDash panel resemble WordPress admin appearance. [`npm`](https://www.npmjs.com/package/emdash-classic-theme)

### Utility & ops

- [emdash-docker](https://github.com/mariandenys/emdash-docker) — Run EmDash CMS locally with Docker — 3 commands to spin up a full blog. [`npm`](https://www.npmjs.com/package/emdash-docker)
- [emdash-inbox](https://github.com/proverbiallemon/emdash-inbox) — Inbox-by-Google-style mailbox UI for EmDash CMS, with Cloudflare Email Service transport built in. [`npm`](https://www.npmjs.com/package/emdash-inbox)
- [emdash-fields](https://github.com/bnomei/emdash-fields) — Structured JSON fields (object, structure, link, choices editors). [`npm`](https://www.npmjs.com/package/@bnomei/emdash-fields)
- [emdash-plugin-analytics](https://github.com/MosierData/emdash-plugin-analytics) — Google Tag Manager, GA4, and ad platform tracking — one-click setup with call tracking. [`npm`](https://www.npmjs.com/package/emdash-plugin-analytics)
- [emdashlearn](https://github.com/emdash-learn/emdashlearn) — Open source LMS plugin for EmDash — courses, progress, and learning on the edge. [`npm`](https://www.npmjs.com/package/emdashlearn)
- [emdash-lms](https://github.com/tohaitrieu/emdash-lms) — Learning Management System — courses, memberships, quizzes, certificates with Stripe and Sepay payments. [`npm`](https://www.npmjs.com/package/emdash-lms)
- [emdash-forms-builder](https://github.com/hassantafreshi/emdash-forms-builder) — Full-featured form builder with drag-and-drop, multi-step forms, submissions, and support portal. [`npm`](https://www.npmjs.com/package/@emdash-cms/plugin-forms-builder)
- [fastcurve-audit-log](https://emdashcms.org/plugins/fastcurve-audit-log) — Admin audit trail with hashed login source fingerprints. [`emdashcms.org`](https://emdashcms.org/plugins/fastcurve-audit-log)
- [fastcurve-form-email](https://emdashcms.org/plugins/fastcurve-form-email) — Email notifications for contact form submissions. [`emdashcms.org`](https://emdashcms.org/plugins/fastcurve-form-email)
- [fastcurve-visitor-tracker](https://emdashcms.org/plugins/fastcurve-visitor-tracker) — Privacy-minimal visitor and page-view stats using hashed visitor keys. [`emdashcms.org`](https://emdashcms.org/plugins/fastcurve-visitor-tracker)
- [wp-emdash](https://www.emdashbits.com/plugins/wp-emdash) — Plugins to help you transition from WordPress to EmDash. [`npm`](https://www.npmjs.com/package/@emdash-cms/wp-emdash)
- [@plugdash/autobuild](https://github.com/plugdash/plugdash) — Fires a Cloudflare Pages / Netlify / Vercel build hook on every publish. [`npm`](https://www.npmjs.com/package/@plugdash/autobuild)
- [@plugdash/shortlink](https://github.com/plugdash/plugdash) — Short URLs created on publish. [`npm`](https://www.npmjs.com/package/@plugdash/shortlink)
- [@plugdash/tocgen](https://github.com/plugdash/plugdash) — Auto-generated table of contents. [`npm`](https://www.npmjs.com/package/@plugdash/tocgen)
- [@plugdash/readtime](https://github.com/plugdash/plugdash) — Estimated reading time + word count. [`npm`](https://www.npmjs.com/package/@plugdash/readtime)
- [emdash-plugin-reading-progress-bar](https://github.com/david-macias/emdash-plugin-reading-progress-bar) — Reading progress bar that measures the article, not the whole page. Floating edge bar, corner pills, or full-width; no tracking. Native plugin. [`npm`](https://www.npmjs.com/package/emdash-plugin-reading-progress-bar)
- [404-viewer](https://github.com/devondragon/emdash-plugins) — Admin viewer for the built-in 404 log table. [`npm`](https://www.npmjs.com/package/@devondragon/emdash-plugin-404-viewer)
- [emdash-plugin-slack](https://www.npmjs.com/package/emdash-plugin-slack) — Slack notifications when content is published. [`npm`](https://www.npmjs.com/package/emdash-plugin-slack)

## Themes & starters

> Community-built unless noted. Not an endorsement — check each theme's license and maintenance status before using.

### Official

- [EmDash Templates](https://github.com/emdash-cms/templates) — Official starter templates for EmDash. Includes Blog, Marketing, Portfolio, Starter, and Blank variants for both Node.js and Cloudflare Workers. [`npm`](https://www.npmjs.com/package/emdash)

### Community Themes

- [Masthead](https://github.com/ondelva/astro-theme-masthead) — Newspaper-style news theme for EmDash. Made for editorial teams: many authors, sections, and desks. Free (MIT) with a Pro edition adding podcast, membership, and forms. [`npm`](https://www.npmjs.com/package/@ondelva/astro-theme-masthead), [Live Demo](https://masthead-free.ondelva.com)
- [Pilcrow](https://github.com/ondelva/astro-theme-pilcrow) — Typography-first Astro blog theme. Free (MIT). [`npm`](https://www.npmjs.com/package/@ondelva/astro-theme-pilcrow), [Live Demo](https://pilcrow-free.ondelva.com)
- [Gazette](https://github.com/ondelva/astro-theme-gazette) — Issue-based magazine theme for Astro. Free (MIT). [`npm`](https://www.npmjs.com/package/@ondelva/astro-theme-gazette), [Live Demo](https://gazette-free.ondelva.com)
- [Astroplate (emdash branch)](https://github.com/zeon-studio/astroplate/tree/emdash) — Astro + TailwindCSS + TypeScript starter template powered by EmDash, by Zeon Studio.
- [emdash_classic_theme](https://github.com/marks-zyz/emdash-classic-theme) — Admin theme that makes EmDash panel resemble WordPress admin appearance.
- [emdash-admin-theme-classic](https://github.com/marks-zyz/emdash-admin-theme-classic) — Classic admin theme for EmDash CMS.
- [relink](https://github.com/giffeler/relink) — URL shortener and link management for EmDash CMS.
- [Bravada](https://github.com/vhscom/emdash-theme-bravada) — WordPress Bravada theme port with landing bands as `/section` blocks, shop and portfolio included (GPL).
- [Lexington Themes](https://lexingtonthemes.com/templates/astro-emdash-templates) — 44 themes with Astro + EmDash variants.
- [Bidview EmDash Sites](https://github.com/Bidviewllc/bidview-emdash-sites) — Monorepo for EmDash-powered sites: Robert Shearing Clinic, Audiologist Directory, Audiology and Hearing Centers, Campbell Hearing Solutions, Lakeside Lactation, MAICO Audio, Rose Hearing Healthcare Centers, Chicago Marketing Agency.
- [emdash_property_web_builder](https://github.com/RealEstateWebTools/emdash_property_web_builder) — Real estate website with EmDash CMS and Property Web Builder backend, deployed on Cloudflare Workers.
- [awebsomestuff/emdash-template-magazine](https://github.com/awebsomestuff/emdash-template-magazine) — Magazine / digital newspaper template / 杂志 / 数字报纸模板.
- [awebsomestuff/emdash-template-event](https://github.com/awebsomestuff/emdash-template-event) — Event / conference template / 活动 / 会议模板.
- [awebsomestuff/emdash-template-podcast](https://github.com/awebsomestuff/emdash-template-podcast) — Podcast template / 播客模板.
- [awebsomestuff/emdash-template-shop](https://github.com/awebsomestuff/emdash-template-shop) — Shop / e-commerce template / 商店 / 电商模板.
- [awebsomestuff/emdash-template-blog-pro](https://github.com/awebsomestuff/emdash-template-blog-pro) — Feature-rich blog template (Cloudflare Workers + D1 + R2).
- [awebsomestuff/emdash-template-docs](https://github.com/awebsomestuff/emdash-template-docs) — Documentation template for products, APIs, and open-source projects.
- [awebsomestuff/emdash-template-personal](https://github.com/awebsomestuff/emdash-template-personal) — Minimalist personal portfolio and CV template.
- [awebsomestuff/emdash-template-portfolio](https://github.com/awebsomestuff/emdash-template-portfolio) — Minimal portfolio template for creative work (Cloudflare Workers).
- [awebsomestuff/emdash-template-marketing](https://github.com/awebsomestuff/emdash-template-marketing) — Conversion-focused landing page template (Cloudflare Workers).
- [awebsomestuff/emdash-template-restaurant](https://github.com/awebsomestuff/emdash-template-restaurant) — Restaurant / cafe template (La Maison) for EmDash CMS.
- [emdash-alchemy-template](https://github.com/jcheese1/emdash-alchemy-template) — EmDash + Alchemy + Cloudflare Workers template.
- [emdash-astro-template-1](https://github.com/Begin-Source/emdash-astro-template-1) — EmDash blog template for Cloudflare Workers + D1 + R2.
- [emdash-blog-template](https://github.com/Haissir/emdash-blog-template) — Standalone EmDash blog CMS template for ShipKit.
- [emdash-theme-minimal-blog](https://github.com/nozo-moto/emdash-theme-minimal-blog) — Minimal blog theme.
- [emdash-theme-persona-bio](https://github.com/ahmetcigsar/emdash-theme-persona-bio) — Personal profile + blog theme for EmDash + Astro.
- [emdash-themes (saviour123)](https://github.com/saviour123/emdash-themes) — EmDash portfolio template for Cloudflare Workers.
- [emdash-theme-sylee-newsletter](https://github.com/siygle/emdash-theme-sylee-newsletter) — Newsletter theme inspired by sylee.dev ([preview](https://sylee.dev/newsletter/)).
- [emdash-site-blog-starter](https://github.com/WellDunDun/emdash-site-blog-starter) — AI-ready marketing + blog starter (D1/R2, search, RSS, modular blocks).
- [emdash-templates-aio](https://github.com/taicv/emdash-templates-aio) — All-in-one CMS template: admin, marketing pages, blocks, and blog.
- [emdash-templates-aio-cloudflare](https://github.com/taicv/emdash-templates-aio-cloudflare) — All-in-one EmDash template preconfigured for Cloudflare deploy.
- [emdash-starter (traone)](https://github.com/traone/emdash-starter) — General-purpose Cloudflare Workers starter (posts, pages, tags; tinywind base).
- [astro-emdash-sqlite-r2-starter](https://github.com/milzamsz/astro-emdash-sqlite-r2-starter) — Self-hostable marketing + blog + docs (SQLite + R2), typed pages, FTS, SEO.
- [astro-emdash-libsql-r2-starter](https://github.com/milzamsz/astro-emdash-libsql-r2-starter) — Astro + EmDash starter for Dokploy with native libSQL + Cloudflare R2.
- [cloudflare-free-emdash-starter](https://github.com/saviour123/cloudflare-free-emdash-starter) — Minimal EmDash blog on Cloudflare Workers + D1 + R2.
- [kultusblend blog](https://github.com/kultusblend/emdash-template-blog) — Blog starter for Cloudflare Workers.
- [kultusblend marketing](https://github.com/kultusblend/emdash-template-marketing) — Marketing starter for Cloudflare Workers.
- [kultusblend portfolio](https://github.com/kultusblend/emdash-template-portfolio) — Portfolio starter for Cloudflare Workers.
- [mise](https://github.com/mo3moha/mise) — Reservation / booking template: Astro 6 + Workers + D1, i18n, email flow.
- [Reef](https://github.com/alohapixelcom-hash/reef) — Bilingual EN/FR Astro blog theme with EmDash back office.
- [crafted](https://github.com/adpena/crafted) — Portfolio and campaign action-page engine on EmDash + Cloudflare.
- [minastro](https://github.com/frankievalentine/minastro) — EmDash-first personal-site template (Astro + Cloudflare Workers) ([demo](https://minastro.pages.dev)).
- [Biolink](https://github.com/bitdoze/emdash-biolink-theme) — Link-in-bio theme: profile, socials, reorderable blocks, per-page theming (Workers + D1/R2).
- [DashingCommerce-template](https://github.com/vidarbrekke/DashingCommerce-template) — Astro + EmDash storefront starter for DashingCommerce (Node + Cloudflare).
- [emdash-mika-template](https://github.com/bnomei/emdash-mika-template) — Astro + EmDash storefront starter for Mika (cart, wishlist, checkout fixtures).
- [emdash-theme-mainstreet](https://github.com/ecropolis/emdash-theme-mainstreet) — Service-business theme: pricing, team, hours, booking CTAs ([demo](https://mainstreet.superherotech.ai)).
- [emdash-theme-supper](https://github.com/ecropolis/emdash-theme-supper) — Restaurant theme: structured menu, hours, gallery, reservations ([demo](https://supper.superherotech.ai)).
- [TerraSuite](https://github.com/havenswift-hosting/terrasuite-emdash) — Estate-agency template: property collection, filtered search, area pages ([demo](https://emdash.terrasuite.uk/)).
- [template-marketing](https://github.com/dinkuskit/template-marketing) — Marketing-site starter.
- [template-services](https://github.com/dinkuskit/template-services) — Services-business starter.
- [template-store](https://github.com/dinkuskit/template-store) — Store starter with blocks + AI Commerce.
- [tcg-emdash-starter](https://github.com/KURTEcl/tcg-emdash-starter) — Starter for TCG players: decklists and tournament reports.
- [app-emdash (Quant Cloud)](https://github.com/quantcdn-templates/app-emdash) — EmDash CMS template for Quant Cloud.
- [PhimDash](https://github.com/xxmisaoxx/PhimDash) — Online movie-watching theme (KKPhim API, HLS player, Workers-ready).
- [emdash-bootstrap-theme](https://github.com/gabrielepiccinnu/emdash-bootstrap-theme) — Bootstrap 5 theme for EmDash.

## Resources

- [EmDash Bits](https://www.emdashbits.com) — Independent guide, plugin registry, and showcase for EmDash CMS. [`GitHub`](https://github.com/theweekendprojects/awesome-emdash)
- [emdashcms.org](https://emdashcms.org) — Community marketplace for EmDash plugins and themes. Open, MIT-licensed, sandboxed and AI-reviewed before shipping. [`GitHub`](https://github.com/chrisjohnleah/emdashcms-org)
- [EmDash CMS Dev](https://www.emdashcms.dev) — Practical EmDash CMS guide for evaluators and builders covering themes, plugins, hosting, and WordPress migration. [`GitHub`](https://github.com/chrisjohnleah/emdashcms-org)
- [EmDash CMS Everything](https://emdashcmseverything.com) — Comprehensive EmDash CMS guide covering what's real today, what's early, and resources for evaluators, migrators, and builders.
- [EmDash docs](https://docs.emdashcms.com) — Official documentation.
- [Building an EmDash plugin](https://docs.emdashcms.com) — See the docs' plugin guide for hooks, storage, admin UI, API routes, and Portable Text block types.
- [Is EmDash production ready?](https://astronin.com/guides/emdash-production-readiness/) — Status check of EmDash 1.8.0 by type of site, with the changes in each release since 1.0.
- [jdevalk/skills](https://github.com/jdevalk/skills) — Agent skills for EmDash plugin CI/CD, SEO, and content quality — includes emdash-github-actions for automated npm publishing, SEO audits, and readability checks. [`GitHub`](https://github.com/jdevalk/skills)
- [EmDash Directory](https://emdash.directory) — Plugin directory and search.
- [Hyphio](https://hyphio.com) — Managed EmDash hosting on Cloudflare with a dashboard for domains, backups and plugins. Paid after a 7-day free trial.
- [Plugins.EmDashCMS.com](https://plugins.emdashcms.com) — Official plugin registry.
- [emdashcmseverything](https://emdashcmseverything.com/) — another plugin registry.
- [bearBoy80/awesome-emdash](https://github.com/bearBoy80/awesome-emdash) — Bilingual (Chinese/English) curated list with extensive coverage of plugins, tools, templates, and live sites.
- [aceitw/awesome-emdash](https://github.com/aceitw/awesome-emdash) — Plugin-focused curated list with many community plugins.
- Find every published plugin on npm by the [`emdash-plugin` keyword](https://www.npmjs.com/search?q=keywords:emdash-plugin).
- Another emdash site [aceitw/awesome-emdash](https://www.emdashcms.dev/)

## Other EmDash Awesome Lists

> Community-maintained Awesome Lists for EmDash. Each has its own focus and curation approach.

- **bearBoy80/awesome-emdash** — Most comprehensive, bilingual (Chinese/English), includes plugins, templates, tools, tutorials, videos, and live sites. Focuses on completeness.
- **aceitw/awesome-emdash** — Plugin-focused with detailed npm package listings and plugin categories. Good for discovering community plugins.
- **theweekendprojects/awesome-emdash** — This repo. Focused on plugins with clear descriptions and categories. Maintained by The Weekend Projects.

## Native (Trusted-Only) Plugins

> Plugins that use EmDash's trusted-only hooks (like `page:fragments`) cannot be sandboxed and therefore don't go in the official registry. These require manual installation.

- [emdash-tracking-scripts](https://github.com/ShaneMuir/emdash-tracking-scripts) — GTM/GA4/Lead Forensics injection via `page:fragments` hook. Native (trusted-only) plugin. [`npm`](https://www.npmjs.com/package/@shanemuir/emdash-tracking-scripts)

## Live Sites Built on EmDash

> Community sites running EmDash in production. If you have a site you'd like to add, [open a pull request](https://github.com/theweekendprojects/awesome-emdash/pulls).

- [Every Bit Texas](https://everybittexas.com) — Community-driven history site with photo submissions, social media embeds, and AI-powered SEO. Built by Marcus Shaw with multiple custom EmDash plugins.
- [Mason James](https://masonjames.com) — AI implementation notes, writing, and project showcase. Built on a forked EmDash stack with PR #1366 contributions.
- [Chicago Gang History](https://chicagoganghistory.com) — Comprehensive archive of 20th century Chicago gang history with 134 gang histories, 89 neighborhoods, and 1,869 mapped territories.
- [ProposalMint](https://proposalmint.com) — AI grant-intelligence workspace for nonprofit readiness, opportunity matching, and evidence-backed proposals (featured on Mason James site).
- [Centerpiece by The Chefette SRQ](https://masonjames.com/projects/chefette-srq/) — Role-aware operations portal for premium personal-chef menus, receipts, visits, and client care.
- [Avenue941 Attendance App](https://masonjames.com/projects/avenue941/) — Multi-site ministry operations app for attendance, volunteer compliance, reporting, prayer requests, and enrollment data.
- [emdash-better-auth demo](https://theweekendprojects.com) — Reference implementation of email/password + social auth via Better Auth.
- [star-lite-docs](https://star-lite.gruntmods.com) — Starlight-style documentation theme for EmDash (by @gruntlord5).
- [EmdashBits](https://www.emdashbits.com) — Independent guide, plugin registry, and showcase for EmDash CMS.
- [DashCommerce demo](https://dashcommerce.dev) — Full WooCommerce-equivalent commerce demo site built on EmDash.
- [Cabu Labo](https://cabu-labo.co.jp) — Japanese site with ~60 pages migrated from WordPress. Built on EmDash with D1 + R2 on Cloudflare Workers.
- [Tomoru AI](https://tomoru-ai.jp) — Company site built on EmDash.
- [Q-Lu](https://q-lu.co) — Medical wig salon site in Matsumoto, Japan, migrated from WordPress. Built on EmDash with D1 + R2 on Cloudflare Workers.
- [Freedom Times News](https://freedomtimes.news/) — Agent-managed content (Markdown to Portable Text via MCP), video editing via subtitles + R2 upload, isolated staging/production.
- [GPT.gekko.de](https://gpt.gekko.de/) — WordPress blog migrated to EmDash with Codex update management.
- [Space.gekko.de](https://space.gekko.de/) — WordPress blog migrated to EmDash with Codex update management.
- [Chicagoganghistory.com](https://chicagoganghistory.com/) — 400-page WordPress site (40-80K visitors/month) migrated in 2 days using Claude Fable.
- [Vividx.tech](https://vividx.tech/) — WordPress site migration — "Best decision ever."
- [Studiobraad.nl](https://studiobraad.nl/) — Agency website migrated from WordPress.
- [Vsol-adf3c7.workers.dev](https://asseo-emdash.vsol-adf3c7.workers.dev/) — WordPress site conversion to EmDash.
- [NewtonFamilysingers.org](https://www.newtonfamilysingers.org/) — Weebly to EmDash migration with member directory, Stripe ticketing, and custom Astro pages.
- [Seglive.se](https://seglive.se/) — Swedish booking/artist site with artists self-editing profiles, manager multi-profile access, booking/pitch forms.

## Plugins by Every Bit Texas

> Plugins designed and/or built by Marcus Shaw for Every Bit Texas. All use `ebt-` or `emdash-` prefixes.

- [emdash-plugin-store](https://github.com/marcusbellamyshaw-cell/emdash-plugin-store) — Printful print-on-demand storefront with Stripe checkout. [`npm`](https://www.npmjs.com/package/emdash-plugin-store)
- [emdash-plugin-engagement](https://github.com/marcusbellamyshaw-cell/emdash-plugin-engagement) — Post-publish email digests + comment-activity gamification (points, badges, leaderboard). [`npm`](https://www.npmjs.com/package/emdash-plugin-engagement)
- [emdash-plugin-shoebox](https://github.com/marcusbellamyshaw-cell/emdash-plugin-shoebox) — Community photo and story submissions with admin review queue. [`npm`](https://www.npmjs.com/package/ebt-plugin-shoebox)
- [emdash-plugin-gallery-images](https://github.com/marcusbellamyshaw-cell/emdash-plugin-gallery-images) — Multi-image photo gallery field with media library picker. [`npm`](https://www.npmjs.com/package/ebt-plugin-gallery-images)
- [emdash-plugin-brevo](https://github.com/marcusbellamyshaw-cell/emdash-plugin-brevo) — Brevo transactional email delivery for EmDash CMS. [`npm`](https://www.npmjs.com/package/emdash-plugin-brevo)
- [emdash-auto-meta](https://github.com/marcusbellamyshaw-cell/emdash-auto-meta) — AI-generated SEO metadata, image alt text, and taxonomy tagging via MCP server. [`npm`](https://www.npmjs.com/package/emdash-auto-meta)
- [emdash-plugin-social-embed](https://github.com/marcusbellamyshaw-cell/emdash-plugin-social-embed) — Social media post embedding via oEmbed for 10 platforms (YouTube, Vimeo, X, Spotify, TikTok). [`npm`](https://www.npmjs.com/package/emdash-plugin-social-embed)

## Tools & IDE extensions

- [Image Storage Explorer](https://marketplace.visualstudio.com/items?itemName=Azydeco.image-storage-explorer) — Browse Cloudflare R2, Emdash Media Library, AWS S3, Azure, Google Cloud, and local files directly in VS Code. Copy formatted HTML, Markdown, or framework-specific image tags with zero context switching.

## Plugins on emdashcms.org

> Plugins currently listed in the [emdashcms.org](https://emdashcms.org) registry. Every version is sandboxed, scanned, and AI-reviewed before publishing.

- [Form Mailer](https://emdashcms.org/plugins/form-mailer) — Reliable contact and lead-form email delivery for EmDash with spam protection and provider-based sending. Audit: passed. [`emdashcms.org`](https://emdashcms.org/plugins/form-mailer)  
  Publisher: coleprice • Downloads: 386

- [SerpDelta](https://emdashcms.org/plugins/serpdelta) — See which pages are climbing or dropping in Google — right in your EmDash admin. [`emdashcms.org`](https://emdashcms.org/plugins/serpdelta)  
  Publisher: ben-spp • Downloads: 340

- [EmDash Rating](https://emdashcms.org/plugins/emdash-rating) — Add star ratings to your posts and pages. Let visitors rate content with a beautiful 1–5 star widget. [`emdashcms.org`](https://emdashcms.org/plugins/emdash-rating)  
  Publisher: 99points • Downloads: 182

- [fastcurve-audit-log](https://emdashcms.org/plugins/fastcurve-audit-log) — Admin audit trail with hashed login source fingerprints; reads users only to label actors. Audit: passed. [`emdashcms.org`](https://emdashcms.org/plugins/fastcurve-audit-log)  
  Publisher: ankit-fastcurveservices • Downloads: 163

- [fastcurve-form-email](https://emdashcms.org/plugins/fastcurve-form-email) — Email notifications for contact form submissions via the site email pipeline. Audit: passed. [`emdashcms.org`](https://emdashcms.org/plugins/fastcurve-form-email)  
  Publisher: ankit-fastcurveservices • Downloads: 158

- [fastcurve-visitor-tracker](https://emdashcms.org/plugins/fastcurve-visitor-tracker) — Privacy-minimal visitor and page-view stats using hashed visitor keys only. Trust tier: AI-reviewed. Audit: warning. [`emdashcms.org`](https://emdashcms.org/plugins/fastcurve-visitor-tracker)  
  Publisher: ankit-fastcurveservices • Downloads: 129

- [emdash-plugin-bulk-upload](https://emdashcms.org/plugins/emdash-plugin-bulk-upload) — Bulk upload admin page plugin for EmDash CMS: a drag-and-drop queue that creates draft entries (with optional linked translations) for every uploaded file. Audit: passed. [`emdashcms.org`](https://emdashcms.org/plugins/emdash-plugin-bulk-upload)  
  Publisher: afonsojramos • Downloads: 45

## Contributing

Found a plugin that's missing, or shipped one yourself? [Open a pull request](https://github.com/theweekendprojects/awesome-emdash/pulls) — see [CONTRIBUTING.md](CONTRIBUTING.md) for the one-line format and where it goes. Corrections and de-duplications are just as welcome.

---

<sub>Maintained by [The Weekend Projects](https://theweekendprojects.com). This is a community list and is not affiliated with or endorsed by the EmDash team.</sub>
