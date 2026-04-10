# Pre-Launch Technical Checklist

**When to run this:** 4–6 weeks before launch  
**Time estimate:** 3–8 hours depending on your stack  
**Goal:** Ensure your application won't embarrass you or lose you users in the first 48 hours

---

## How to Read This Checklist

- **[CRITICAL]** — Must be done before launch. Non-negotiable.
- **[HIGH]** — Strong recommendation. Skip at your own risk.
- **[NICE]** — Polish. Do if you have time.

---

## Section 1: Environment & Infrastructure (est. 1–2 hours)

**Why this matters:** Production environments have a habit of behaving differently from development. Catching those differences before users do is infinitely better than discovering them live.

- [ ] **[CRITICAL]** Production environment is completely separate from staging and development
  - *Why:* A misconfigured environment variable pointing prod at a dev database has caused more than one catastrophic data loss incident.
- [ ] **[CRITICAL]** All environment variables are set correctly in production (not hardcoded, not using dev values)
  - *Why:* Leaked API keys cost money. Dev keys with lower limits cause mysterious failures under real load.
- [ ] **[CRITICAL]** `.env` files, `secrets/`, and any credential files are in `.gitignore` and NOT in your repository
  - *Tool:* Run `git log --all --full-history -- "*.env"` to verify no env files were ever committed
- [ ] **[CRITICAL]** You have tested the full sign-up → use → cancel flow in production (not staging)
  - *Why:* Payment processors, OAuth providers, and email services often behave differently in production mode.
- [ ] **[HIGH]** Database backups are automated and you have tested restoring from a backup
  - *Tool:* [PlanetScale](https://planetscale.com) (free tier), [Supabase](https://supabase.com) (built-in backups), or cron job to S3
  - *Why:* Backups you've never tested are not really backups.
- [ ] **[HIGH]** You know your database connection pool limits and have set them appropriately
  - *Why:* Default connection limits are usually too high for serverless or too low for concurrent traffic spikes.
- [ ] **[HIGH]** SSL/TLS certificate is installed and auto-renewal is configured
  - *Tool:* Let's Encrypt + Certbot, or your hosting provider handles it (Vercel, Fly.io, Railway all do)
- [ ] **[HIGH]** Your domain's DNS is pointed at production, not staging
- [ ] **[NICE]** You have a staging environment that mirrors production as closely as possible
- [ ] **[NICE]** Infrastructure is defined as code (Terraform, Pulumi, or at minimum a setup script)
  - *Why:* When something breaks, you want to be able to rebuild quickly and confidently.

---

## Section 2: Authentication & Sessions (est. 30–60 min)

**Why this matters:** Auth bugs are trust-destroying. A user who can access another user's data, or who gets mysteriously logged out, will never come back.

- [ ] **[CRITICAL]** Password hashing uses bcrypt, argon2, or scrypt — NOT MD5, SHA1, or plain SHA256
  - *Tool:* [bcrypt.js](https://github.com/kelektiv/node.bcrypt.js), or use an auth provider like [Clerk](https://clerk.com), [Auth0](https://auth0.com), [Supabase Auth](https://supabase.com/docs/guides/auth)
- [ ] **[CRITICAL]** Session tokens are cryptographically random and sufficiently long (≥128 bits)
- [ ] **[CRITICAL]** Sessions are invalidated on logout (server-side, not just cookie deletion)
  - *Why:* If you only delete the cookie client-side, old tokens remain valid — a serious security hole.
- [ ] **[CRITICAL]** "Forgot password" flow uses time-limited, single-use tokens (not the user's email as a token)
- [ ] **[CRITICAL]** There is no way to enumerate valid user accounts via the login or forgot-password form
  - *Why:* Returning "that email is not registered" helps attackers build lists. Return "if that email exists, you'll get a reset link."
- [ ] **[HIGH]** JWT tokens (if used) have an expiry set and are validated on every request
- [ ] **[HIGH]** OAuth callback URLs are whitelisted to prevent open redirects
- [ ] **[HIGH]** CSRF protection is in place for all state-changing forms
  - *Tool:* Most modern frameworks handle this — verify it's actually enabled.
- [ ] **[HIGH]** "Remember me" functionality uses a separate long-lived token, not an extended session
- [ ] **[HIGH]** Account lockout or rate limiting is in place for login attempts
  - *Tool:* [Upstash Rate Limiting](https://upstash.com/docs/redis/sdks/ratelimit/overview), or a simple Redis counter
- [ ] **[NICE]** Multi-factor authentication (MFA/TOTP) is available for users who want it
  - *Tool:* Most auth providers include this; [Speakeasy](https://github.com/speakeasyjs/speakeasy) if DIY
- [ ] **[NICE]** Login activity log so users can see recent sign-ins

---

## Section 3: API & Endpoint Security (est. 30–60 min)

**Why this matters:** Every exposed endpoint is an attack surface. Most SaaS apps have authorization bugs that are only discovered when someone actually probes them.

- [ ] **[CRITICAL]** Every API endpoint that accesses user data checks that the authenticated user owns/has access to that data (authorization, not just authentication)
  - *Why:* It's trivially easy to add auth middleware but forget to add ownership checks inside the handler. Test by creating two accounts and trying to access account A's data with account B's token.
- [ ] **[CRITICAL]** API keys or tokens are never logged in plain text in your application logs
- [ ] **[CRITICAL]** File upload endpoints validate file type (not just extension) and have a maximum file size
- [ ] **[HIGH]** All user-supplied input that gets inserted into a database uses parameterized queries, not string concatenation
  - *Why:* SQL injection is still in the OWASP Top 10 in 2024. ORMs protect you most of the time, but raw queries are traps.
- [ ] **[HIGH]** API responses don't leak internal data (database IDs that expose your scale, stack traces, internal paths)
- [ ] **[HIGH]** Rate limiting is applied to all public and authenticated endpoints
  - *Tool:* [Upstash](https://upstash.com), [Redis](https://redis.io), [nginx rate limiting](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html)
- [ ] **[HIGH]** Webhooks from third-party services (Stripe, etc.) are verified using signature validation
  - *Why:* Without signature validation, anyone can send fake webhook events to your endpoint.
- [ ] **[HIGH]** CORS is configured to only allow your own frontend domain, not `*`
- [ ] **[NICE]** API versioning is in place (even if only `/v1/`)
- [ ] **[NICE]** OpenAPI/Swagger docs exist for internal reference

---

## Section 4: Error Handling (est. 1–2 hours)

**Why this matters:** Your app will have errors. The question is whether your users get a cryptic stack trace or a useful, friendly message. Errors also contain sensitive data you don't want exposed.

- [ ] **[CRITICAL]** Production error messages do NOT include stack traces, file paths, or database query details
  - *Why:* Stack traces reveal your file structure, library versions, and sometimes variable values — all useful to an attacker.
- [ ] **[CRITICAL]** A global error handler catches unhandled exceptions and returns a generic 500 page
- [ ] **[CRITICAL]** 404 and 403 pages exist and look like the rest of your app (not a framework default)
- [ ] **[HIGH]** Payment failures show a clear, specific message (card declined vs. insufficient funds vs. expired card)
  - *Why:* Vague payment error messages cause users to abandon rather than fix the issue.
- [ ] **[HIGH]** Form validation errors appear inline, next to the relevant field — not just at the top
- [ ] **[HIGH]** Network errors (offline, timeout) are handled gracefully with a retry option where possible
- [ ] **[HIGH]** If a user tries to do something they're not authorized to do, the error message explains what they need (upgrade plan, verify email, etc.) rather than just "access denied"
- [ ] **[NICE]** Error pages include a way to contact support or report the issue
- [ ] **[NICE]** Long-running operations show progress indicators, not silent waiting

---

## Section 5: Monitoring Setup (est. 1–2 hours)

**Why this matters:** You can't fix what you can't see. On launch day you want to know immediately if something breaks — not find out from an angry tweet.

- [ ] **[CRITICAL]** Error tracking is installed and tested (you've confirmed errors actually appear in the dashboard)
  - *Tool:* [Sentry](https://sentry.io) (free tier: 5k errors/month), [Bugsnag](https://www.bugsnag.com), [Rollbar](https://rollbar.com)
- [ ] **[CRITICAL]** Uptime monitoring is configured with alerts to email/SMS/Slack
  - *Tool:* [Better Uptime](https://betterstack.com/uptime) (free), [UptimeRobot](https://uptimerobot.com) (free tier), [Freshping](https://www.freshworks.com/website-monitoring/)
  - *Why:* Without uptime monitoring, you might sleep through 4 hours of downtime on launch night.
- [ ] **[HIGH]** Server/application metrics are being collected (CPU, memory, response times, request rate)
  - *Tool:* [Datadog](https://www.datadoghq.com) (14-day trial), [New Relic](https://newrelic.com) (free tier), or your hosting provider's built-in dashboard
- [ ] **[HIGH]** Database query performance is being logged (slow query log enabled)
- [ ] **[HIGH]** You have set up alerts for high error rates (e.g., >1% of requests erroring)
- [ ] **[HIGH]** Payment processing errors are alerted immediately (not caught in a daily report)
- [ ] **[NICE]** A status page exists so users can check service health themselves
  - *Tool:* [Statuspage.io](https://www.atlassian.com/software/statuspage) ($0 for basic), [Instatus](https://instatus.com) (free tier)
- [ ] **[NICE]** Synthetic monitoring tests your critical user flows (signup, login, core action) on a schedule

---

## Section 6: Deployment Process (est. 30–60 min)

**Why this matters:** A broken deployment process is just as dangerous as broken code. If you can't deploy reliably, you can't fix things fast when it matters.

- [ ] **[CRITICAL]** You have a documented (even if brief) deployment process — someone else could follow it
- [ ] **[CRITICAL]** Database migrations run automatically as part of deployment (or have a clear manual process)
  - *Why:* The worst production incidents come from code that's deployed but the database schema doesn't match.
- [ ] **[HIGH]** You can roll back to the previous version in under 10 minutes
  - *Why:* You will need to do this at some point. Know how before you need to.
- [ ] **[HIGH]** Deployment doesn't require downtime (zero-downtime deploys)
  - *Tool:* Blue-green deployments, rolling restarts — supported by Fly.io, Railway, Heroku, most modern platforms
- [ ] **[HIGH]** CI/CD runs tests before deploying to production
- [ ] **[NICE]** Feature flags let you disable specific features without a full rollback
  - *Tool:* [Unleash](https://www.getunleash.io) (free self-hosted), [Flagsmith](https://flagsmith.com) (free tier), [LaunchDarkly](https://launchdarkly.com)

---

## Sign-Off

Before marking this checklist complete, do a final walkthrough:

- [ ] Create a fresh test account in production and complete the full onboarding flow
- [ ] Trigger a test error to confirm it appears in your error tracking dashboard
- [ ] Check your uptime monitor shows your site as "up"
- [ ] Confirm your backup from yesterday/today can be restored

**Total estimated time:** 3–8 hours  
**Recommended completion:** 4 weeks before launch
