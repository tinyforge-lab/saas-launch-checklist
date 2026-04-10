# SaaS Founders Tech Stack Reference

### Analytics
*   **PostHog:** Free up to 1M events/mo. Best for product analytics, session replay, and feature flags in one place.
*   **Plausible:** $9/mo start. Privacy-focused alternative to GA4 with simple dashboard.
*   **Google Analytics (GA4):** Free. Overkill for early stage; complex data model slows down decision-making.

**Early-Stage Pick:** **PostHog**. Use the free tier until you hit 1M events, then upgrade or switch to Plausible for pure traffic tracking. Avoid GA4 unless you need deep SEO marketing attribution later.

### Error Tracking
*   **Sentry:** Free for 5k errors/mo. Industry standard with excellent stack traces and release correlation.
*   **Highlight.io:** Open source self-hosted option for full visibility without vendor lock-in.

**Early-Stage Pick:** **Sentry**. The friction of setting up self-hosted Highlight is not worth the savings until you hit 5k errors/month consistently. Sentry’s developer experience accelerates debugging significantly.

### Payments
*   **Stripe:** 2.9% + 30¢. Full control, standard integration, requires your own VAT handling for EU/UK.
*   **Lemon Squeezy:** Merchant of Record (MoR). Handles global VAT and compliance automatically. Higher fees but removes tax headache.

**Early-Stage Pick:** **Lemon Squeezy**. For a solo founder or small team, the time saved on tax compliance outweighs the slightly higher fee structure. Switch to Stripe later if margins are tight at scale.

### Email
*   **Resend:** Free 3k/mo. Modern API-first approach with excellent TypeScript SDK integration.
*   **Postmark:** Reliable transactional delivery for larger volumes.
*   **AWS SES:** Cheapest per email at massive scale ($0.10/1,000), but requires significant infrastructure to manage reputation and bounces.

**Early-Stage Pick:** **Resend**. The DX advantage over raw API integrations pays off in developer velocity. It is cheap enough for early traction before requiring AWS SES migration.

### Authentication
*   **Clerk:** Free 10k MAU. Pre-built UI components, excellent security defaults, and fast setup.
*   **NextAuth (Auth.js):** Free self-hosted. Maximum flexibility but requires maintenance of token storage and session logic.
*   **Auth0:** Enterprise features, but pricing scales aggressively and is often overkill for early SaaS.

**Early-Stage Pick:** **Clerk**. 10k MAU on the free tier covers most startups in the first two years. Building auth from scratch (NextAuth) introduces security risks you don't need to manage yet.

### Database
*   **Supabase:** Free 500MB storage + 2GB bandwidth. Postgres with built-in Auth, Storage, and Realtime subscriptions.
*   **Neon:** Serverless Postgres free tier with excellent branching capabilities for CI/CD workflows.
*   **PlanetScale:** MySQL-based; free tier is now restricted mostly to sandbox/dev environments. Production scaling costs are higher.

**Early-Stage Pick:** **Supabase**. The ecosystem integration (Auth + DB in one) reduces the initial architectural complexity by half compared to stitching together separate services.

### Hosting
*   **Vercel:** Free for frontend/Next.js projects. Optimized deployment pipeline, but backend functions can get expensive quickly.
*   **Railway:** $5/mo starter plan. Simple pricing for full-stack apps (Postgres + API).
*   **Fly.io:** Runs Docker containers globally. Great for stateful services needing low latency regions.

**Early-Stage Pick:** **Hybrid**. Use **Vercel** for the frontend/next.js app and **Railway** or **Fly.io** for the backend API and database to avoid Vercel's function bill shock.

### Monitoring & Uptime
*   **Better Uptime:** Free 10 monitors. Essential external checking for availability with alerting via Slack/Discord.
*   **Datadog:** Complete observability but expensive; steep learning curve.
*   **Sentry:** Includes basic infrastructure monitoring alongside error tracking.

**Early-Stage Pick:** **Better Uptime**. You need to know when your site is down immediately. Datadog’s cost and complexity are unjustified before you have a dedicated SRE or complex microservices architecture.

### Customer Support
*   **