# Research: Champion Life Insurance - MaxBounty Exclusive - SOI (US), MGID native

## 1. Offer check
- **Offer:** Champion Life Insurance (MaxBounty offer ID 26462), owned and operated by MaxBounty. Visitors can get a
  free life insurance quote. It is a lead form, not an insurer.
- **Conversion:** single opt-in, one page, name and email. **$4.00 fixed per lead. Cap: 20 a day.** US, all devices.
- **Allowed traffic:** contextual, display, search, social, native, mobile ads, email, brand bidding. **Not allowed:** incentive.
- **Search restrictions:** none. **Prepop:** `&x=` plus encoded firstName / lastName / email. Not used: our pages don't collect either.
- **First screen of the offer (from the screenshot):** "Do you currently have a Life Insurance policy?" Yes / No.
- **Slug:** `champion-life` · **Vertical:** Insurance (life) · **EPC:** not given.
- **Test budget:** $50 split across 3 angles (~$16.67 each), all at once.

### Affiliate link (RedTrack campaign `6b26819036dc12d4b8d5a190`)
The link as given carries MGID macros (`{click_id}`, `{click_price}`, ...). MGID fills those only in the ad's own URL. So:
- Buttons use `https://link.go-wealthymedia.com/6b26819036dc12d4b8d5a190?sub=<angle>`.
- The **MGID ad URL** is the lander plus all the macros. The pages forward `sub1`-`sub16`, `ref_id` and `cost` to RedTrack,
  and drop any macro MGID left unfilled.
- This needs the RedTrack campaign to send visitors **straight to the offer**. If the landers are added inside that same
  campaign, the buttons must use RedTrack's lander click URL instead, or visitors loop.
- RedTrack only sees visitors who click a button. Read total spend and lander CTR in MGID.
- `sub=<angle>` may not show in RedTrack reports; `sub1` (campaign) and `sub2` (teaser) also tell the angles apart.
- Tested Dec 24, 2026 with two server clicks: the link goes straight to MaxBounty offer 26462, but RedTrack passed
  `S2=000000000000000000000000` (a zero click ID), with and without our `sub` tag. Either RedTrack ignores server traffic
  or clicks aren't being recorded. Check with a real phone click before spending.

### Policy check: MGID
- MGID lists financial products and services as **restricted**: transparent, risks disclosed, no misleading claims.
  Nothing specific to life insurance was found. Confirm with the MGID manager.
- Editorial-style pages carry "Advertisement" or "Advertorial" at the top, plus terms, privacy (cookies included), contact and disclosure.
- Fake navigation is not allowed, so the template's section menu was removed from both advertorials.
- No fake urgency, sensational phrasing, or mismatch between ad and page.
- Images: 16:9 preferred, at least 492x328, WebP accepted. Titles up to 90 characters (65 in the API). Ad text 75, CTA 30.
- All of this was read as search summaries; mgid.com pages were blocked from the build environment.

## 2. Avatar
1. **Who:** US adults, about 35-60, partnered or raising kids, middle income, often with a mortgage. Some have a small
   policy through work. Busy, tired in the evening, reading news and lifestyle sites on a phone.
2. **Top 10 pain points:**
   1. "We should sort that out" comes up every year and nothing happens.
   2. They assume it costs too much and never check.
   3. They don't know how much coverage they need.
   4. Term, whole and universal are confusing.
   5. They dread sales calls after filling in a form.
   6. The subject is uncomfortable to raise with a partner.
   7. They don't know how much coverage they have through work.
   8. They don't know what happens to it if they change jobs.
   9. Other bills come first.
   10. They worry about health questions or an exam.
3. **Already tried:** relying on the work plan, opening comparison sites and closing them, asking a relative, an agent
   meeting that felt like a pitch, waiting for "a better time".
4. **What makes them click now:** recognising their own procrastination, a question they can't answer about their work
   coverage, seeing how many others are in the same spot, and a small first step with no commitment.
5. **Where they are online:** news, weather and lifestyle sites (where native widgets run), Facebook, YouTube, Reddit
   personal finance threads, employer benefits portals.

Points 1-3, 7-9 are backed by the sources below. The rest is judgement: no forum threads could be read.

**Competitor notes:** both ad-spy tools were unavailable (spy.house needs reconnecting, the AdPlexity subscription is
inactive), so no live competitor ads were pulled.

## 3. Angle scores (cold native reader, mostly mobile)
| Angle | Score | Why |
| --- | --- | --- |
| Pain Point | 5 | Putting it off is the shared experience; it needs no claim and leads to a small step. |
| Curiosity | 4 | "Does work coverage come with you?" is a real open question with a short, true answer. |
| Social Proof | 4 | Real public proof: 38% of U.S. adults say they need coverage or more of it (2026 survey). |
| Direct Benefit | 3 | The offer only promises a free quote; no price, speed or approval claim can be made. |
| Fear | 2 | Factual versions exist, but it is easy to overdo, risky in native review, and can hit grieving readers. |

**Picked:** Pain Point, Curiosity, Social Proof. **Skipped:** Direct Benefit (thin), Fear (sensitive).

## 4. Formats (Advertorial + Quiz)
| Page | Angle | Format | Why |
| --- | --- | --- | --- |
| `pain.html` | Pain Point | Advertorial | A story about putting it off; native readers expect an article. |
| `curiosity.html` | Curiosity | Quiz | The headline is a question, and quick taps suit mobile. No ZIP: the offer doesn't ask for one. |
| `social-proof.html` | Social Proof | Advertorial | The survey reads as an article, with its source named. |

## 5. Images
- Newly made: pain hero (settings model, 2 credits), and 6 with the cheaper `z_image` model because credits ran out.
- Reused from earlier campaigns in this repo: curiosity hero, answers 1 and 4, pain inline 1 and 2, social-proof inline 1 and 2.

## Sources
- LIMRA, 2026 need gap (38%, about 92 million): https://www.limra.com/en/trending-topics/publications/marketfacts/2026/92-million-reasons-to-talk--about-life-insurance
- LIMRA, 2026 facts sheet: https://www.limra.com/siteassets/newsroom/liam/2026/facts-about-life-insurance.pdf
- LIMRA, 2026 PR toolkit (about three-quarters overestimate cost): https://www.limra.com/siteassets/newsroom/liam/2026/2026-barometer-member-pr-toolkit.pdf
- Kiplinger, reasons for not buying: https://www.kiplinger.com/personal-finance/life-insurance/why-americans-dont-have-the-life-insurance-they-need
- Progressive, work coverage after leaving: https://www.progressive.com/answers/employer-life-insurance-after-termination/
- Western & Southern, conversion and portability: https://westernsouthern.com/life-insurance/group-life-insurance-conversion-and-portability
- MGID restricted content: https://help.mgid.com/which-content-is-restricted-or-prohibited-on-mgid
- MGID prohibited practices: https://help.mgid.com/prohibited-practices-for-advertising
- MGID landing page checklist: https://www.mgid.com/blog/compliance-checklist
- MGID ad specs: https://help.mgid.com/ad-creation-requirements
- RedTrack landers: https://help.redtrack.io/knowledgebase/landing-page/

All of these were read as search summaries, not the full pages.
