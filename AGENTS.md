# StudioAds Help Center: writing instructions

## About this project

- Customer documentation for StudioAds (https://studioads.io), built on [Mintlify](https://mintlify.com).
- Pages are MDX files with YAML frontmatter; navigation and branding live in `docs.json`.
- Pushing to `main` on GitHub deploys the site.
- Preview locally with `npx mint dev` (http://localhost:3000). Check links with `npx mint broken-links`.

## Audience

Customers of StudioAds: small businesses, freelancers and agencies who build websites and run
Meta and Google ads. They are not developers. Never document platform administration
(anything under `/dashboard/*`, packs, providers, cron jobs, captcha, newsletter settings).

## Terminology

| Use | Not |
|---|---|
| Lab | builder, editor |
| Ads project | campaign project |
| Ads agent, the agent | bot, AI assistant |
| Approvals | review queue |
| Contacts | leads (in headings); "leads" is fine in running text |
| Brand profile | company profile |
| Lab credits, Fix credits | tokens, points |
| plan | pack (the app sometimes says "pack" in Subscription: quote the UI there) |
| Insights → SEO / Audit | dashboard analytics |

UI labels are quoted exactly as the app shows them, in **bold**: click **Publish**.

## Facts and limits

- Every fact must come from the product. Never invent features, numbers, prices or integrations.
- Plan quotas (credits, number of brands, websites, audits, GEO checks, visible contacts…)
  differ per plan and can change: write "depends on your plan" and link to
  https://studioads.io/pricing. Fixed limits built into the product (file sizes, character
  limits, safety limits) can be stated.
- Lab has no undo or version history: do not describe one.
- Team members exist (roles Manager, Specialist, Viewer; see `agency/team.mdx`). There is no client portal and no per-user language switch.

## Branding

- The logo is the StudioAds icon only, no wordmark. It is black (#000000) everywhere, favicon included (source: the "Black and White Modern Decor Studio Logo" SVG).

## Credits

- Credit costs on `account/credits.mdx` are typical ranges, derived from how the app meters AI work. If the model routing or margin changes in the admin, update that page.

## Style

- Active voice, second person ("you"), sentence-case headings, one idea per sentence.
- Bold for UI elements, code formatting for URLs, DNS records and placeholders.
- Curly braces must be inside code formatting in MDX (for example `{name}`).
- Use `<Steps>` for procedures, `<Note>`/`<Tip>`/`<Warning>` sparingly.
