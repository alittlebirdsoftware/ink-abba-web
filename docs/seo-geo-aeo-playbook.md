# Playbook: SEO, GEO and AEO audit and fixes

How the InkAbba site was audited and fixed between 2026-11-18 and 2026-11-20, written so the same process can be run on another site, starting with the MatterLine marketing site (matterline.ai). Section 9 lists what is different about MatterLine.

**Terms**
- **SEO:** ranking in ordinary search results.
- **GEO (generative engine optimization):** being read and cited by AI tools such as ChatGPT, Perplexity and Google's AI Overviews.
- **AEO (answer engine optimization):** being the quoted answer in answer boxes, "People also ask" and voice search.

**InkAbba source files**
- The full spec: `docs/specs/local-search-seo-geo-aeo.md`
- The code: `src/lib/structuredData.ts`, `src/app/llms.txt/route.ts`, `scripts/check-seo.test.mjs`

## 1. The process

| Step | What happens | InkAbba result |
|---|---|---|
| 1. Audit | Score the site: PageSpeed Insights, plus a checklist for SEO, GEO and AEO (§2) | Google SEO 100; checklist about 80 / 45 / 35 |
| 2. Compare | A matrix against the site it replaces, or against competitors (§3) | A 3-page PDF matrix against the old GoDaddy site |
| 3. Confirm the business model | Decide which rules apply before recommending anything (§4) | Service-area business with no storefront, which changed the advice |
| 4. Write a spec | Each requirement with the files it touches and a "done when" test, grouped into phases (§5) | 5 phases; the code-only work comes first |
| 5. Build a phase | Build it, then run the automated checks, lint, types and a production build | Phase 1, then Phase 2 |
| 6. Deploy and verify | Push, wait for the build, run the same checks against the live site | 12 of 12 pass on the live site |
| 7. Owner inputs | Facts only the owner can give, which turn on content that is already built | Waiting on Brian |

Ask the owner before steps 4 and 5. Several of the corrections came from the owner, not the audit:
- the domain row was dropped from the matrix as moot;
- the business is not a storefront;
- the spec was regrouped into different phases.

## 2. The audit

### 2.1 Official measures (PageSpeed Insights, mobile)
- Run it at pagespeed.web.dev in the built-in browser pane.
  - The PSI API returned 429 (out of quota).
  - Running Lighthouse through `npx` was blocked by the auto-mode classifier.
- Record performance, accessibility, best practices and SEO, plus the time until the main content shows (LCP), the time until the page is fully drawn, and layout shift while loading (CLS).
- Run it on the home page and on one inner page.
- **Only the PageSpeed SEO score is an official measure.** GEO and AEO have no standard score. The checklist scores below are estimates, so label them that way.

### 2.2 The checklist (scored out of 100 for SEO readiness, GEO and AEO)

**SEO basics**
- Number of pages, and whether each one is in the sitemap
- A distinct, descriptive `<title>` on each page
- A meta description on each page
- Exactly one canonical tag on each page
- An `<h1>` that describes the offer, and headings in order
- Alt text on images
- A preview image for shared links (`og:image` and a Twitter/X large card)
- No browser errors on load

**Structured data** (JSON-LD, checked with validator.schema.org and Google's Rich Results Test)
- The right business type
- Address handled correctly for the business model (§4)
- Hours that are actually correct. InkAbba's old site published "Monday closes at 3:30 am" and weekends as 00:00–00:00.
- A valid `url`, with `https://`
- A description
- Services, FAQ, reviews, and links to profiles (`sameAs`)

**GEO and AEO**
- The text can be read without running scripts
- AI crawlers are allowed in `robots.txt`
- A separate page for each service or product
- Question headings, each answered in the first sentence
- FAQ markup
- Reviews or proof on the site
- Specific, checkable facts
- An `/llms.txt`

**Other**
- Email addresses exposed publicly
- Contact paths
- Spam protection on forms

## 3. The comparison matrix

- **Format:** HTML, then a PDF printed with headless Chrome:
  ```bash
  "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu --no-pdf-header-footer --user-data-dir=<scratch dir> --print-to-pdf=<out.pdf> file://<in.html>
  ```
- **Columns:** Item | Old | New | Winner.
- **Sections:** Overall, PageSpeed, SEO basics, Structured data, GEO and AEO, Other. Then "Where the old one still wins" and "Gaps", with each gap split into "can fix in code now", "needs the owner" and "outside the site" (for example the Google listing).
- **Leave out rows that can't change the decision.** The domain row was removed because the new site takes over the domain when it launches.
- **Where:** `reports/`, which is not committed.

## 4. Confirm the business model first

Getting this wrong produced advice that had to be retracted. The first InkAbba draft recommended publishing the street address and map coordinates. The owner then said there is no storefront. Google's rules say a service-area business must hide its address, and breaking them risks suspension and removal from the map pack.

| Model | Structured data | Google Business Profile |
|---|---|---|
| Storefront (customers visit) | `LocalBusiness` with the full address and `geo` | Show the address |
| Service-area (goes to the customer or delivers): InkAbba | `LocalBusiness` with the city only; `areaServed` lists the cities; never `streetAddress`, `postalCode` or `geo` | Hide the address and list service areas |
| Online or SaaS, not local: MatterLine | `Organization` plus `SoftwareApplication` (or `Product`); no `LocalBusiness` | Usually none; the map pack doesn't apply |

## 5. The spec

- **File:** `docs/specs/<topic>.md`
- **Sections:**
  1. background, with a table of current and target scores;
  2. constraints that apply to every requirement;
  3. one section per phase;
  4. what the owner needs to supply;
  5. external listings;
  6. the domain move;
  7. what was decided against;
  8. order of work.
- **Each requirement has:** an ID (SD-1, SEO-1, AEO-1 …), the problem, the change with exact files, and "Done when". When a phase is built, update the status line and record anything that changed from the plan.

**The constraints that shaped every InkAbba requirement**
- **No invented facts.** Every business promise comes from one facts object. A missing fact simply isn't shown, and that also covers FAQ answers and structured data.
- **One source.** Structured data, `llms.txt` and FAQ markup are generated from the same content as the pages, never typed twice.
- **Same name and phone everywhere.** Use the name exactly as the Google listing spells it ("Ink Abba"), with the brand spelling ("InkAbba") as an alternate name.
- **Privacy.** No email address in public HTML, structured data, `llms.txt` or browser JavaScript. Keep it in a server-only module, because dev builds don't drop unused code, so a shared constant still ends up in the browser's JavaScript.

**Phases, by what blocks them**

| Phase | Contents | Blocked by |
|---|---|---|
| 1. Machine-readable | Structured data, `llms.txt`, automated checks | Nothing |
| 2. Pages and sharing | Canonical tag, preview image, question headings, FAQ markup; specific details (GEO-2) | Nothing, except GEO-2, which needs the owner's facts |
| 3. Owner facts | Service areas, warranties, fees, terms | The owner |
| 4. External listings | The Google Business Profile | The owner |
| 5. Domain move | Site address, redirects, Search Console | Launch |

## 6. The fixes, as built for InkAbba

| ID | Fix | How it was built | Notes for reuse |
|---|---|---|---|
| SD-1 | Business structured data | `localBusiness()` in `src/lib/structuredData.ts`, output in the site layout on every page. Fixed `@id` `${SITE_URL}/#business`; name as on the listing; logo; phone in E.164 format; city-only address; `areaServed` only when set; `hasMap` and `sameAs` = the Google profile link; opening hours; `hasOfferCatalog` listing each service | Serialise with `JSON.stringify(...).replace(/</g, "\\u003c")` so text can't close the script tag |
| SD-2 | Service structured data | `serviceData(service)` on each service page: `name`, `serviceType`, `description`, `url`, `provider: {"@id": businessId}`, `areaServed` | Point back to the business by `@id`; never repeat its details |
| SD-3 | Breadcrumbs | `breadcrumbs([{name, path}])`, as `BreadcrumbList` structured data on inner pages | The names must match the page headings |
| GEO-1 | `/llms.txt` | `src/app/llms.txt/route.ts`, statically generated, `text/plain`. Contains a summary, the no-storefront line, services with links, contact details (phone, hours, city), quote links, 3 reviews with first names only, and more links | Generated from the same content. No email or street address. Not listed in the sitemap |
| OPS-1 | Automated checks | `scripts/check-seo.test.mjs` (`node:test`, no dependencies); run with `npm run check:seo` or `SITE_CHECK_URL=https://… npm run check:seo` | Reads the sitemap and checks every page (details below) |
| SEO-1 | Canonical tag everywhere | The home page was the only page without one; added `alternates: { canonical: "/" }` | Check that every page has exactly one |
| SEO-2 | Preview image | `src/app/opengraph-image.png` (1200×630), drawn as HTML and screenshotted with headless Chrome (`--screenshot --window-size=1200,630`), plus `opengraph-image.alt.txt` and `twitter: { card: "summary_large_image" }` | Logo on a white card on the brand background, with a one-line offer and the city |
| AEO-1 | Question headings | 16 section headings rewritten as the questions people search, each opening with an answer of 30 words or fewer ("Yes. …", "It depends on …") | Uses only existing text and facts; a section whose fact is missing drops out |
| AEO-2 | FAQ markup | `faqPage(service)` builds `FAQPage` structured data from the sections whose heading ends in "?" | It can't drift from the page. Since 2023 Google shows FAQ rich results only for government and health sites, so this is for AI tools, not Google's results page |
| GEO-2 | Specific details | Not built: it needs the owner's facts (error codes handled, cartridge numbers, label sizes) | Target 400+ words of the page's own content per service page |

**What `check-seo.test.mjs` checks**
1. The sitemap lists pages and each one returns 200.
2. Every page has a title (10+ characters) and a description (30+ characters).
3. Every page has exactly one canonical tag.
4. Every page has `og:image` (an absolute URL), width 1200, height 630 and alt text, plus `twitter:card` = `summary_large_image`.
5. No page contains an email address (the check ignores `@2x.` image names) or the street name.
6. Every page has the business data, with the right name, `@id` and city, no forbidden keys (`streetAddress`, `postalCode`, `geo`), and no email in the structured data.
7. The service catalog matches the service pages exactly.
8. Each service page has a `Service` entry that points back to the business, plus 2-step breadcrumbs.
9. The last breadcrumb on each request page matches its `<h1>`.
10. FAQ questions match the visible `<h2>` and `<h3>` headings, in order, and each answer appears in the visible text. Strip `<script>` first, because the structured data repeats the answers.
11. Each service page has 2 or more questions, each with a first sentence of 30 words or fewer.
12. `llms.txt` is served as `text/plain`, lists every service, and has no email or street address.

Mark checks for unbuilt work with `{ todo: "Phase N, ID" }`. They then report without failing the run, and the marker comes off when the work ships. Run the checks against the live site before building, too: they should fail there, which proves they detect the gap.

## 7. Building, deploying and verifying

1. Build the phase.
2. Run `check:seo` against the dev server, then lint, types, the existing tests and a production build. Note any lint warning that was already there.
3. Make one commit per phase on a branch, with the trailer `Co-Authored-By: smoovly.dev`. Fast-forward main and push.
4. Wait for the hosting build to finish, in the background.
5. Run `check:seo` against the live URL, and spot-check the HTML with `curl`.
6. Re-run PageSpeed and save the scores in `reports/`.
7. Run Facebook's Sharing Debugger and LinkedIn's Post Inspector only after the domain is final, because they cache the URL they see.

## 8. Lessons

- **Absolute URLs follow the site-URL setting.** Before the domain move they point at the preview host. That is expected, and the domain move is a settings change.
- **Phrase the report for the owner.** "Official-address tag" was read as a postal address. Say "canonical tag (the page's preferred web address)".
- **Owner-facing claims need a second look,** for example "We reply within 2 minutes" repeated in `llms.txt`.
- **Some things are outside the site.** Google listing fixes (hide the address, add service areas, correct the hours) go in a checklist for the owner.
- **Next.js on this machine:** running `next build` while the dev server runs breaks the dev server. Stop it, `rm -rf .next`, then restart.

## 9. MatterLine: what changes

From a first look on 2026-11-21: the `matterline-site` repository README and `CLAUDE.md`, plus requests to the live https://matterline.ai. **This is not the audit;** step 1 still has to be run.

**What the live site has now**
- **Hash-routed single page.** The 5 public pages (Home, How it works, California discovery, Security, Book a demo) are sections of one HTML file, reached by `#home`, `#discovery` and so on. Search engines ignore everything after `#`, so the whole site is one URL to Google, with one title and one description. This is the largest SEO item, and InkAbba had no equivalent. The likely fix is for `build/build.py` to also write one file per page (`public/<page>/index.html`), each with its own title, description, canonical tag and structured data, while the hash-routed preview keeps working.
- **Not there yet:**
  - `/sitemap.xml` returns 404;
  - `/llms.txt` returns 404;
  - there is no canonical tag, no `og:` or Twitter tags, and no structured data;
  - `robots.txt` allows everything, which is fine.
- **21 `<h1>` elements in the public HTML,** for 5 public pages. Check whether the 17 sequestered pages are shipped hidden, and whether the leak gate should remove them.

**How the business model changes the work**
- MatterLine is B2B software for California family-law firms, not a local business. Use `Organization` and `SoftwareApplication` (with `applicationCategory: "BusinessApplication"`, `operatingSystem: "Web"`), not `LocalBusiness`.
- There is no Google Business Profile or map-pack work. California is the market, not a service area.
- Without real reviews there is no `aggregateRating`. Never invent one.

**How the repository changes the work**
- The content is edited by Brian through the Smoovly content loop: `content/*.json`, `names.json`, `pricing.json` and `claims.json`. All metadata, structured data, `llms.txt` and FAQ markup must be generated from those files by `build/build.py`, so his edits flow through, the same "one source" rule as InkAbba.
- The checks belong in the repository's own Python validators (`build/validate.py` and `build/selftest.py`, which CI already runs), not in a Node test. Keep the same list of checks as in §6.
- The site's rules (README, "Rules this site follows") limit what FAQ answers may say: no "AI lawyer", and no accuracy percentages without a methods note. Answers must match `claims.json` and the claims ledger.
- The internal Playbook route already has a search and AI-answer plan, competitor research and per-page SEO/GEO/AEO review notes. Start the audit from those.
- There is no old site to compare against, so compare against 2 or 3 competitors from the Playbook's research, or skip the matrix.
- Hosting is Amplify app `d22g4cwevrgvlw` (dev account), which builds `main`. The checks run against https://matterline.ai.
