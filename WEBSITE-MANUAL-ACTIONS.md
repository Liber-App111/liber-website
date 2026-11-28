# Website refresh: manual actions

Branch: `website-refresh-2026-09` · Updated 21 September 2026 (pricing and plans confirmed)

This lists only what needs you. Everything else in the refresh is done on the branch. The site must not go live while any item marked **Before merge** is open. The two quote consents were also marked in the pages themselves (highlighted in yellow, or as dashed placeholder frames).

This file is blocked from the public site by a rule in `netlify.toml`.

---

## 1. Push the branch to GitHub

**WHY IT IS NEEDED**
The work was done in a clone of `Liber-App111/liber-website`. The session had no GitHub credentials.

**WHAT I NEED TO PROVIDE/DO**
Apply the supplied patch or bundle and push the branch. Do not merge.

**WHERE IT GOES**
GitHub, branch `website-refresh-2026-09`.

**WHEN IT SHOULD BE DONE**
First. A branch push does not change production.

## 2. Product facts: RESOLVED

All confirmed by Adam on 21 September 2026. The site already matches each one, so no content change was needed.

- **Backdating** is supported. The site says "If it happened yesterday, change the date" and "Add moments from earlier days".
- **The free plan needs no card.** The site says "No card needed".
- **GST.** Liber is not currently registered for GST, so the website must not say prices include GST. It shows $9.00 AUD a month and $90.00 AUD a year and makes no GST claim.
- **Cancelling.** Liber Plus can be cancelled through the app. The site says "cancel whenever you like", which is consistent.
- **Account and record deletion** is handled through support@liber.net.au. The site makes no deletion claim; support@liber.net.au is its listed contact.

## 3. Recognition screenshot: RESOLVED

Confirmed by Adam on 21 September 2026. The "What Liber has noticed across your moments" card (Watching & listening, 3 moments) is explicitly approved as the substitute for the surfing screenshot.

If LIB-REC-02-D is signed and renames the card, this screenshot will need replacing then.

## 4. Consent for the two quotes: RESOLVED

Resolved 21 September 2026:
- Zephyr has consented to the homepage quote.
- The unnamed parent has consented to the quote on "Am I doing enough?".

The in-page consent markers have been removed.

## 5. Lisa's agreement to the example Learning Record strip: RESOLVED

Resolved 21 September 2026. Lisa has given consent for the example Learning Record strip to be published. The strip shows pages 1, 3, 4 and 12, with Bodhi's first name, school year and state, photos of both boys, and counts from her journal. It is on the Learning Record page. Adam's approval as parent was given earlier.

## 6. Decide the co-parents page

**WHY IT IS NEEDED**
Family sharing is now confirmed as a Liber Plus feature, but the page does not match what is confirmed:

- It says both parents can add moments to one record. How family sharing actually behaves is not confirmed.
- It invites visitors to "Try it free", while family sharing is a Plus feature.

The page is unlinked from the navigation and footer, out of the sitemap and `llms.txt`, and marked `noindex`. Its content is unchanged and it still has 15 em dashes.

**WHAT I NEED TO PROVIDE/DO**
Describe what family sharing lets a second parent do (view only, add moments, or something else). Then choose:
- rewrite the page to match and re-link it; or
- remove the page, with a redirect to the homepage.

**WHERE IT GOES**
`for-separated-families/index.html`, navigation, `sitemap.xml`, `llms.txt`.

**WHEN IT SHOULD BE DONE**
Before the convention. It is not blocking the merge while unlinked.

## 7. Get a true vector version of the logo

**WHY IT IS NEEDED**
The `image_50.svg` supplied on 21 September is a 500×541 PNG wrapped in an SVG file (a Figma export), not vector artwork. The site's screen logos are fine, but print and large display need real vector paths. `favicon.svg` also still wraps a raster.

**WHAT I NEED TO PROVIDE/DO**
Commission, or export from the original design file, SVGs made of paths: full lockup, horizontal, tree only, one-colour and reversed. Transparent background, no tagline.

**WHERE IT GOES**
`images/`, and replace `favicon.svg`.

**WHEN IT SHOULD BE DONE**
Before any print material. It is not blocking the website.

## 8. Raise the in-app example record wording with your developer (not a website change)

**WHY IT IS NEEDED**
The example record inside the app (EXAMPLE RECORD viewer) contains lines that conflict with Liber's own standards and the website:

- **Screen 2:** "A selection of days, not every day". This contradicts the site's distinction that a portfolio is a selection and a Learning Record is the broader record.
- **Screen 6:** "LIBER NOTICED" interpretations presented as if Recognition already works at full depth.
- **Screen 9:**
  - "A boy who is not yet reading", a deficit statement;
  - "got every word on his spelling list right", a score, next to screen 2's "No scores, levels or grades";
  - a February to August narrative with the child as the subject and a trajectory.

None of these screens is used on the website. The website task did not touch the app.

**WHAT I NEED TO PROVIDE/DO**
Decide whether to have the example record revised in the app.

**WHERE IT GOES**
The Liber app, not this repository.

**WHEN IT SHOULD BE DONE**
When convenient. Parents see this record in the app today.

## 9. Merge and deploy

**WHY IT IS NEEDED**
Netlify publishes `main` to liber.net.au.

**WHAT I NEED TO PROVIDE/DO**
When `validate_site.py --release` passes, open a pull request and merge it yourself.

**WHERE IT GOES**
GitHub, then Netlify.

**WHEN IT SHOULD BE DONE**
Last.

## 10. Your NSW guide article (optional)

**WHY IT IS NEEDED**
The article is outside the refresh and was not edited. It has 58 em dashes, and it is your signed piece.

**WHAT I NEED TO PROVIDE/DO**
Say whether you want its punctuation brought into line.

**WHERE IT GOES**
`guides/nesa-home-visit-evidence/index.html`.

**WHEN IT SHOULD BE DONE**
When convenient.

## 11. Ask your legal adviser about the Terms (optional)

**WHY IT IS NEEDED**
The Terms (1 March 2026):
- describe Liber as in "beta";
- describe paid tiers as including printing "reports for approval";
- describe cancellation by contacting Liber, whereas Plus can now be cancelled through the app (confirmed 21 September 2026).

The confirmed plans and app wording now differ: Plus is unlimited moments, voice capture, family sharing, and preparing and exporting Learning Records, and the app says "Cancel whenever you like". The website does not change legal text.

**WHAT I NEED TO PROVIDE/DO**
Decide with your adviser whether to update the Terms.

**WHERE IT GOES**
`terms/index.html`.

**WHEN IT SHOULD BE DONE**
Soon after launch.

---

# Redesign 2026-11 (branch `website/redesign-2026-11`, local only, NOT pushed)

## R1. Before merge: Cherie's consent
The homepage quotes Cherie verbatim: "…a place for me to record what Lenny is learning (not what I was teaching!)" and "Liber gives all of these experiences a place to land." No recorded permission was found. Her consent must also cover naming her son, Lenny. The quote carries a dashed DEV-ONLY marker (`.needs-consent`). Remove the class once she has agreed; or replace the quote.

## R2. Before merge: which product does the site describe?
New signups land in the V1 app (V2 is enabled only for family 30). V1 shows and charges Liber Plus at $12 AUD a month (legacy Stripe price; V1 checkout sends no billing_interval). The current live site describes V2: $9/$90, 20 moments a month, voice capture, family sharing, Record, Recognition, Learning Records. This branch describes V1 as it is today. If V2 becomes the signup destination instead, swap the pricing back to $9/$90 and restore the V2 features.

## R3. Learning Record page: DONE on this branch (28 Nov)
`/learning-record/` is rewritten as an accurate portfolio-export page in the new design (URL kept for SEO). Navigation is renamed to "Portfolios" on every page and `llms.txt` is corrected. The old example Learning Record strip (V2 output; Lisa consented) is no longer used on this branch; the images remain in `images/`. The unlinked `for-separated-families` page still describes family sharing (item 6 above).

## R2 update (28 Nov 2026): pricing now $9
Adam approved and Claude applied the checkout fix: subscription_type.price_live_id now points at the $9 AUD/month Stripe price (price_1UFWU0Br406doYrI1Aie7syj), and the V1 Subscription page shows $9 (WeWeb v631). The branch now shows $9 AUD a month. The $90 annual plan is NOT advertised, because V1 checkout has no annual option (only the V2 page does).

## Revision 2 (28 Nov 2026)
- Typography: Manrope for headings and body. Fraunces italic is kept only for small accents (eyebrows, dates, step labels).
- The sample family is renamed to Lachlan and Noah everywhere: hero card, product panels and the export sample image.
- Testimonial anonymised: "…a place for me to record what my son is learning (not what I was teaching!)", A homeschooling mum. R1 still applies: consent must be confirmed before deployment, and the dashed DEV ONLY marker remains.
- How Liber works: four product panels reproduce the real V1 screens (capture bar, filtered journal, subject filter, real export template) with the fictional family.
- New "Find anything" section, covering Journal search (live since v630/v631).

## R4. Photography from Lisa's account: NOT used
Lisa's recorded consent (21 Sep) covers only the example Learning Record strip. There is no consent for other photos from her account, and they show identifiable children, so none were taken or used.
To use them:
- Lisa (and Adam as parent) approve a specific shortlist in writing;
- faces are cropped, or photos are chosen without identifiable children;
- the consent is recorded here.

## R5. Insights / Records / V2 calendar: not featured
- The V2 calendar and Records exist only for V2 (family 30), not for new signups.
- No V1 Insight screenshot was added, because no real screenshot with presentable data was available. Add one once a presentable account exists.

## Revision 3 (28 Nov 2026)
- Testimonials removed from the homepage. The "homeschooling mum" quote and the Zephyr quote had no recorded consent; Zephyr is on the LIVE site today. To restore either, record written consent here.
- Photography: 12 photo files from family 30 (plus archery, baked into the second export sample page) (the founder's household), chosen by Claude at Adam's instruction on 28 Nov. Preference given to photos with no identifiable face (hands, animals, objects, backs, distant figures). Photos with recognisable faces: lr-canoe (side profiles), lr-horse, lr-archery, lr-paddock (distant). All metadata (EXIF/GPS/comments) stripped; re-encoded WebP at 800 px. Fictional names (Noah, Lachlan, Matilda) are used beside real photos, with a note on the page that names are invented and photos are the founder's own family.
  - Lisa's agreement: these come from Lisa's account. Adam to confirm Lisa is happy before deployment.

## R6. "Coming to Liber" section (hidden)
Family sharing, own categories and the month calendar exist only in V2 (3 accounts: 291, 19, 580). New signups get V1, which has a fixed list of 9 learning areas, one parent per account and no calendar. The section is in the page but `hidden`; view it locally at /?preview=coming. Decide whether to show it, given V2 is paused. Do not show it if there is no committed plan to release these.

## R7. /for-separated-families/ (LIVE, noindex)
The live page says both parents can add moments and invite each other. That is false for new signups. Revision 3 corrects the copy on this branch. Consider fixing live sooner.

## R8. Insights / Record not shown
On the live app (account 291, free, 31 entries): Insight > Patterns shows the "story is unfolding" empty state; Visibility and Record render blank. Not demonstrable, so not featured. The Plus card "Progress over time" repeats the in-app Plus promise but could not be verified; remove it if it doesn't work for Plus.

## Feature accuracy audit (28 Nov 2026) — supersedes R6 and R8 above
- V2 features are shown as implemented, never "coming soon", in a visible "In the new Liber app" section, labelled "New app" and "not yet open to new sign-ups":
  - own categories (APIs 168/169/174/190; in production use by family 30: Mindfulness, coding, Mental health awareness, Social Skills);
  - month calendar (published page /v2-journal-calendar);
  - family sharing (APIs 198/203/204/209, Plus-gated server-side; invitation accepted in production on 24 Sep 2026).
- Sharing is READ access only. POST /observations (165) writes to the caller's own family, and PUT journals (173) is owner-only. The Family screen offers "They can also add moments", but that is not backed by the API (PARTIALLY IMPLEMENTED), so the site never claims shared capture.
- "Progress across weeks, terms and years" and "recent progress" are removed everywhere (UNVERIFIED: V1 Record and Insight render blank or empty on account 291). Restore once verified on a Plus account.
- Free plan is described as "your 30 most recent entries" (V1 API 65 locks entries beyond the 30 most recent on free).
- Pricing: V1 signup = $9 AUD monthly only, verified 28 Nov. V2 has a 20-moments-a-month free cap and a $90/yr option, but neither applies to new signups, so neither is shown.

## Final release decisions (28 Nov 2026, confirmed by Adam)
- Testimonials: permission confirmed for Cherie and Zephyr. Both reinstated ("Cherie, homeschooling mum"; "Zephyr, homeschooling mum"). R1 closed.
- Photos: all approved for publication. R4 closed.
- The site describes Liber V2, which every new sign-up receives. Verified: API 213 /rollout sends any account created after 2026-09-20T11:12Z with no v2_rollout row to V2. Real post-cutover accounts (users 919–944) have V2 families and 37 V2 moments, and zero V1 journals. Existing pre-cutover accounts stay on V1 unless enrolled.
- V2 facts used on the site:
  - Free: 20 new moments a month (fn 73).
  - Plus: unlimited moments, Learning Records (prepare and save as a file; the paid PDF render flag LEARNING_RECORD_PDF_ENABLED is OFF, so "PDF" is never claimed), family sharing (read access), voice capture.
  - Pricing: $9/month or $90/year (subscription_type row 3).
  - Learning Path: every Australian state and territory, NZ, or My own categories.
  - Free data download.
- R6, R7 and R8 above are superseded.
