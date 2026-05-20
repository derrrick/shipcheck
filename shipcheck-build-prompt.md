# Shipcheck One-Shot Build Prompt

```text
Build Shipcheck, a production-quality MVP.

Product:
Shipcheck is a public launch preflight scanner for solo builders and AI-built SaaS apps. A user pastes their app URL. Shipcheck scans the public site and returns a launch-readiness score, critical blockers, warnings, visual screenshots, and a prioritized fix list.

Core positioning:
"Run a preflight before you ship."

Primary user:
Solo SaaS builders, indie hackers, AI/vibe-coded app builders, Cursor/Lovable/Replit/Bolt/v0 users, technical designers, and small startup founders.

Primary job:
Before a user posts their app publicly, Shipcheck should tell them what looks broken, missing, risky, or not launch-ready.

Important:
This MVP should focus on public URL scanning only. Do not build OAuth integrations yet. Do not build deep Stripe/Vercel/Supabase integrations yet. Do not build invasive security scanning. Only inspect public resources from the provided URL.

Tech stack:
- Next.js App Router
- TypeScript
- Tailwind CSS
- shadcn/ui components if available
- Server actions or API routes for scan execution
- Playwright for screenshots
- Cheerio or similar HTML parsing
- Built-in fetch for HTTP checks
- In-memory scan storage for MVP using a module-level Map keyed by scan ID
- Structure storage so it can later be replaced by Supabase
- No external paid APIs required for v1

Pages:
1. Landing page at `/`
2. Scan results page at `/scan/[id]`
3. API route or server action for scan execution

Landing page requirements:
- Hero headline: "Run a preflight before you ship."
- Subheadline: "Paste your app URL. Shipcheck scans launch readiness across screenshots, metadata, links, trust pages, forms, auth paths, checkout signals, exposed-risk patterns, and social previews."
- URL input
- Optional stack checkboxes:
  - Vercel
  - Supabase
  - Firebase
  - Stripe
  - Resend
  - PostHog
  - Plausible
  - Clerk
  - Auth.js
  - Other
- CTA button: "Scan my app"
- Explain the categories Shipcheck checks:
  - Visual readiness
  - Page basics
  - Social preview
  - Broken links
  - Trust pages
  - Forms and contact paths
  - Auth/payment signals
  - Exposed-risk patterns
  - Performance/accessibility basics
- Include pricing cards:
  - Free Scan: $0, limited report
  - Launch Audit: $29, full report + re-scan
  - Connected Audit: $59, coming soon
- Include a disclaimer:
  "Shipcheck checks common launch-readiness issues and obvious public misconfigurations. It is not a replacement for professional security review."

Scan flow:
1. User enters a URL.
2. Normalize the URL.
3. Validate that it is HTTP/HTTPS.
4. Fetch the homepage.
5. Parse HTML.
6. Run public checks.
7. Capture screenshots.
8. Compute launch-readiness score.
9. Create a scan result object.
10. Navigate to `/scan/[id]`.

For MVP, storing scan data in memory is acceptable. Use a clean module-level Map. Isolate storage in a dedicated module so it can later be replaced by Supabase.

Scan result page requirements:
- Show URL
- Show scan date/time
- Show desktop screenshot
- Show mobile screenshot
- Show launch score from 0–100
- Show verdict:
  - 85–100: Clear to launch
  - 65–84: Launch with caution
  - 0–64: Fix before launch
- Show summary cards:
  - Critical blockers
  - Warnings
  - Passed checks
- Show categorized issue list
- Each issue should include:
  - severity
  - title
  - description
  - evidence if available
  - recommendation
  - fix difficulty
- Show CTA card:
  - "Unlock the full launch audit"
  - Include placeholder paid CTA, no Stripe integration required in v1
- Include button to run another scan
- Include disclaimer again in report footer

Data model:

Use these TypeScript types or close equivalents:

```ts
type ScanVerdict = "clear_to_launch" | "launch_with_caution" | "fix_before_launch"

type IssueCategory =
  | "visual_readiness"
  | "page_basics"
  | "social_preview"
  | "trust"
  | "links"
  | "forms"
  | "auth_payment"
  | "security_patterns"
  | "performance_accessibility"

type IssueSeverity = "critical" | "warning" | "info" | "pass"

type FixDifficulty = "easy" | "medium" | "hard"

type ScanIssue = {
  id: string
  scanId: string
  category: IssueCategory
  severity: IssueSeverity
  title: string
  description: string
  evidence?: string
  recommendation: string
  fixDifficulty: FixDifficulty
}

type ScreenshotResult = {
  viewport: "desktop" | "mobile" | "tablet"
  width: number
  height: number
  imageDataUrl?: string
  error?: string
}

type Scan = {
  id: string
  url: string
  normalizedUrl: string
  status: "queued" | "running" | "completed" | "failed"
  score: number
  verdict: ScanVerdict
  issues: ScanIssue[]
  screenshots: ScreenshotResult[]
  createdAt: string
  updatedAt: string
  paid: boolean
  error?: string
}
```

Checks to implement:

1. Page basics

Check:
- URL resolves
- HTTPS is used
- HTML title exists and is not empty
- Meta description exists and is not empty
- Favicon exists via link rel icon or `/favicon.ico` check
- Viewport meta tag exists
- Canonical tag exists
- robots.txt check at `/robots.txt`
- sitemap.xml check at `/sitemap.xml`
- Warn if `noindex` is detected

Severity guidance:
- site does not load: critical
- HTTPS missing: critical
- no title: critical
- missing meta description: warning
- missing favicon: warning
- missing viewport: warning
- missing canonical: info
- missing robots.txt: info
- missing sitemap.xml: info
- noindex detected: warning or critical depending context

2. Social preview

Check:
- `og:title` exists
- `og:description` exists
- `og:image` exists
- `og:image` URL resolves if absolute or can be resolved
- `twitter:card` exists
- `twitter:title` exists
- `twitter:description` exists
- `twitter:image` exists
- Warn if Open Graph image is missing
- Warn if Open Graph image fails to load

Severity guidance:
- missing OG image: warning
- missing OG title/description: warning
- missing Twitter card fields: info/warning

3. Broken links

Check:
- Extract same-origin links from homepage
- Limit to first 25 links
- Ignore `mailto:`, `tel:`, `javascript:`, anchors-only links
- Resolve relative URLs
- Fetch each with HEAD first, fallback to GET
- Flag 4xx/5xx
- Warn for placeholder links:
  - "#"
  - "/todo"
  - "/coming-soon"
  - empty href
  - "javascript:void(0)"
  - "TODO"
  - "TBD"

Severity guidance:
- broken pricing/checkout/signup/support link: critical
- broken normal internal link: warning
- placeholder link: warning

4. Trust pages

Detect likely links for:
- privacy policy
- terms
- contact
- support
- pricing
- refund
- cancellation

Rules:
- Warn if privacy policy is missing
- Warn if support/contact path is missing
- Warn if pricing exists but terms/privacy are missing
- Warn if payment/checkout signals exist but refund/cancellation info is not visible

Severity guidance:
- no privacy policy when pricing/payment exists: critical
- no support/contact path: warning
- no terms when pricing/payment exists: warning
- no refund/cancellation info when paid app is detected: warning

5. Forms and contact paths

Check:
- Detect forms
- Detect submit buttons
- Detect `mailto:` links
- Detect contact/support links
- Warn if no form, mailto, or contact/support link is detected
- Warn if forms exist but no obvious success/error handling can be inferred from markup

Severity guidance:
- no contact path: warning
- form detected but no submit button: warning
- multiple forms but no contact/support route: info/warning

6. Auth/payment signals

Detect links/routes containing:
- login
- signin
- sign-in
- signup
- sign-up
- register
- reset-password
- forgot-password
- pricing
- checkout
- billing
- subscribe
- upgrade

Detect Stripe references in HTML/scripts:
- `checkout.stripe.com`
- `js.stripe.com`
- `pk_live`
- `pk_test`

Rules:
- Warn if `pk_test` is found on a production-looking URL
- Warn if pricing is found but no checkout/subscribe path is found
- Warn if signup/login exists but no forgot/reset-password path is visible
- Warn if checkout/payment signal exists but privacy/support/terms are missing

Severity guidance:
- `pk_test` found on public production URL: warning
- secret Stripe key found: critical
- pricing but no checkout path: warning
- auth but no reset-password path: warning

7. Exposed-risk pattern scan

Scan homepage HTML and linked JS URLs where feasible for obvious exposed patterns. Do not claim full security coverage. Only flag obvious public patterns.

Patterns to flag:
- `sk_live_`
- `sk_test_`
- `SUPABASE_SERVICE_ROLE`
- `SERVICE_ROLE_KEY`
- `DATABASE_URL`
- `PRIVATE_KEY`
- `SECRET_KEY`
- `STRIPE_SECRET`
- `RESEND_API_KEY`
- `.env`
- `NEXT_PUBLIC_SUPABASE_SERVICE_ROLE`
- `VITE_SUPABASE_SERVICE_ROLE`
- `OPENAI_API_KEY`
- `ANTHROPIC_API_KEY`
- `GITHUB_TOKEN`
- `VERCEL_TOKEN`
- `AWS_SECRET_ACCESS_KEY`

Rules:
- Critical for secret-like patterns
- Warning for ambiguous public config patterns
- Warn if source maps are referenced via `sourceMappingURL`
- Do not exploit anything
- Do not attempt to fetch private paths aggressively
- Do not perform vulnerability scanning
- Do not brute force
- Do not attempt login or bypasses

Severity guidance:
- service role / secret / private key exposed: critical
- source map reference: warning
- public anon keys are not automatically critical; explain that some public keys are expected, but verify permissions separately

8. Basic performance/accessibility

Check:
- response time
- HTML size estimate
- h1 exists
- multiple h1 warning
- html lang attribute exists
- count img tags missing alt
- warn if missing alt text count > 0

Severity guidance:
- missing h1: warning
- multiple h1: info/warning
- missing lang attribute: info
- images missing alt: warning if many, info if few
- slow response time: warning
- huge HTML size: info/warning

9. Screenshot and visual readiness checks

Use Playwright to capture screenshots of the provided URL.

Capture:
- Desktop viewport: 1440x1000
- Mobile viewport: 390x844
- Optional tablet viewport: 768x1024 if easy

For each viewport:
- Wait for network idle or reasonable timeout
- Capture above-the-fold screenshot
- Capture full-page screenshot if feasible
- Store screenshot as base64 data URL or public file path for display in report

Analyze basic visual signals:
- Page renders without a blank screen
- Body text is visible
- At least one CTA-like button/link is visible above the fold
- No obvious horizontal overflow on mobile
- No visible app/runtime error text, such as:
  - "Application error"
  - "Unhandled Runtime Error"
  - "500"
  - "404"
  - "Something went wrong"
  - "This page could not be found"
  - "Hydration failed"
  - "Internal Server Error"
- Detect placeholder/template text such as:
  - "Lorem ipsum"
  - "Coming soon"
  - "TODO"
  - "Untitled"
  - "Your app name"
  - "Placeholder"
  - "Insert headline"
  - "Add your text"
- Detect broken image icons if possible
- Flag if page height is suspiciously short
- Flag if mobile page appears to have horizontal scroll
- Flag if body text count is suspiciously low

Report requirements:
- Show desktop and mobile screenshots in the scan result
- Add a "Visual readiness" category
- Include visual issues with severity, evidence, and recommendation
- Add screenshot thumbnails to report summary

Visual readiness scoring:
- blank or failed render: critical
- visible app/runtime error: critical
- no visible CTA above fold: warning
- mobile horizontal overflow: warning
- placeholder text visible: warning
- broken images visible: warning
- suspiciously empty/short page: warning

Scoring:
Start from 100.

Subtract:
- critical issue: -12
- warning: -4
- info issue: -1

Clamp score between 0 and 100.

Verdict:
- 85–100: clear_to_launch
- 65–84: launch_with_caution
- 0–64: fix_before_launch

Passes:
For checks that pass, create optional pass records or show a passed count. Do not clutter the issue list with too many pass items. Prioritize failures/warnings.

UI requirements:
- Clean, polished SaaS aesthetic
- Responsive layout
- Clear visual hierarchy
- Use cards, badges, progress/score indicator
- Severity colors:
  - critical: red
  - warning: amber
  - pass: green
  - info: muted/blue
- Make report feel valuable, not like raw technical logs
- Include issue category filters or grouped sections
- Include desktop/mobile screenshot cards near the top
- Use plain language recommendations, not just technical jargon

Important copy:

Landing page headline:
"Run a preflight before you ship."

Landing page subheadline:
"Paste your app URL. Shipcheck scans launch readiness across screenshots, metadata, links, trust pages, forms, auth paths, checkout signals, exposed-risk patterns, and social previews."

Free result CTA:
"Unlock the full launch audit"

Paid CTA description:
"Get the complete prioritized fix list, re-scan support, and launch report export."

Disclaimer:
"Shipcheck checks common launch-readiness issues and obvious public misconfigurations. It is not a replacement for professional security review."

Report copy examples:
- "Fix before launch"
- "Launch with caution"
- "Clear to launch"
- "Critical blockers"
- "Warnings"
- "Quick wins"
- "Passed checks"
- "What to fix first"
- "What can wait"

Code quality:
- Use clean TypeScript types
- Create reusable scan check functions
- Put scanner logic in `lib/scanner`
- Put scoring logic in `lib/scoring`
- Put issue types in `lib/types`
- Put in-memory storage in `lib/storage`
- Put URL normalization helpers in `lib/url`
- Use defensive error handling
- Do not crash on bad URLs or timeout failures
- Use timeouts for fetch calls
- Limit crawling to avoid abuse
- Avoid invasive scanning
- Avoid authentication attempts
- Avoid payment attempts
- Avoid brute force or vulnerability exploitation
- Only inspect public resources from the provided URL

Suggested file structure:

app/
  page.tsx
  scan/
    [id]/
      page.tsx
  api/
    scan/
      route.ts

components/
  UrlScanForm.tsx
  ScoreCard.tsx
  VerdictBadge.tsx
  IssueList.tsx
  IssueCard.tsx
  ScreenshotPreview.tsx
  PricingCards.tsx
  ScanSummary.tsx

lib/
  types.ts
  scanner/
    index.ts
    pageBasics.ts
    socialPreview.ts
    links.ts
    trust.ts
    forms.ts
    authPayment.ts
    securityPatterns.ts
    performanceAccessibility.ts
    screenshots.ts
  scoring.ts
  storage.ts
  url.ts
  fetchWithTimeout.ts

README.md

Implementation details:

URL normalization:
- If user enters domain without protocol, default to https://
- Reject non-http protocols
- Trim spaces
- Remove obvious tracking hash-only fragments
- Validate with URL constructor

Fetching:
- Use fetch with timeout
- Set a reasonable user-agent like "ShipcheckBot/0.1"
- Follow redirects
- Capture final URL
- Do not crawl more than homepage + 25 same-origin links

Screenshots:
- Use Playwright Chromium
- Set safe timeouts
- Block or ignore excessive network wait if the page never becomes idle
- Handle screenshot failures gracefully and create a warning issue
- Do not fail the entire scan if screenshots fail

In-memory storage:
- Use random UUID for scan ID
- Store scan result in module Map
- If app is redeployed, scans disappear; that is acceptable for MVP
- Mention this in README

README:
Include:
- install steps
- dev command
- Playwright install command if needed
- how scan works
- known MVP limitations
- how to replace in-memory storage with Supabase later
- safety/disclaimer note

Do not include:
- real Stripe integration
- auth
- database setup
- OAuth integrations
- user accounts
- invasive security testing
- background jobs unless necessary

Deliver:
- Complete working app
- Clean UI
- Working scan flow
- Working screenshot capture
- Working issue scoring
- README
- No placeholder TODOs in core user flow
```
