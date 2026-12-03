# Snitch Digital Marketing Audit

**Independent public-data audit | Prepared by Adarsh Kumar | 3 December 2026**

> **Audit question:** Snitch appears effective at earning attention. How well does the post-click experience support discovery, confidence and checkout?

This project reviews Snitch's public-facing digital journey across mobile website performance, checkout and returns, Instagram content, paid-ad visibility, search presence and selected competitors. It translates observations into a prioritized set of testable growth recommendations.

## Project files

- [Interactive audit dashboard](./index.html) — key findings, charts, customer journey, recommendations and measurement plan.
- [PDF presentation](./Snitch_Digital_Marketing_Audit.pdf) — 10-slide summary for quick review.
- [Editable PowerPoint](./Snitch_Digital_Marketing_Audit.pptx) — editable version of the presentation.

## Executive summary

1. **Attention and creator-led content are visible strengths.** The observed Instagram profile had approximately 1.4M followers; one sampled reel had 937K views. In the small content sample, creator/entertainment-led reels outperformed the sampled sale-led reel on views.
2. **Mobile performance is a potential post-click weakness.** The PageSpeed Insights snapshot showed a mobile performance score of 43/100 and failed Core Web Vitals. The deck reports field LCP of 4.2 seconds; a much higher 30.5-second lab LCP came from a throttled low-end-device simulation and should not be used as the representative user experience.
3. **Login and return-policy details may create decision friction.** The observed journey placed coupon access and checkout behind mobile-number login. The deck records a 7-day return window for most buyers and 30 days for SNITCH X members, subject to policy exclusions.
4. **Brand search appears stronger than selected non-brand coverage.** In the observed Google results, Snitch appeared prominently for its brand query and in 3 of 5 first sponsored product positions for “korean pants men”; it was not seen among sponsored products for “oversized shirts for men” in that snapshot.

## Selected evidence snapshot

| Area | Observation recorded in the audit | Interpretation / limitation |
|---|---|---|
| Instagram | ~1.4M followers; 2,821 posts | Public profile snapshot on 3 Dec 2026 |
| Content sample | 937K-view top sampled reel; 6 reels and 4 posts reviewed | Small, non-random sample; not a full content-performance analysis |
| Meta Ad Library | ~1.8K keyword-search results for “snitch” in India | Keyword-search total; may include ads from other pages and is not a count of unique Snitch campaigns |
| Mobile website | PageSpeed mobile score 43/100; field LCP 4.2 s; CWV failed | Snapshot, not a controlled repeat test; lab LCP is separately labelled |
| First load | Approx. 6.9 MB page weight in the recorded test | Test-environment dependent |
| Checkout | Coupon and checkout flow observed behind mobile-number login | Interface/policy observation on the audit date |
| Returns | 7 days for most buyers; 30 days for SNITCH X members | Exclusions and eligibility conditions apply; check live policy before acting |
| Competitor snapshot | Bewakoof and The Souled Store compared on selected public metrics | Not a like-for-like audited market dataset |

All figures above are observations transcribed from the accompanying 10-slide audit and its public-source snapshot. They are not internal Snitch analytics.

## Customer journey diagnosis

**Paid/social discovery → product page → bag → mobile login/OTP → payment**

Potential friction points identified:

- Slow mobile loading can delay product discovery after an ad click.
- A generic ad description or a mismatch between creative and landing page can weaken message continuity.
- Collapsed return information may make policy discovery less immediate.
- Coupon visibility after login can create an avoidable interruption before the user understands the offer.
- A mobile-number login requirement before checkout may add effort for first-time visitors.

These are UX hypotheses based on the observed journey, not measured causes of abandonment or revenue loss.

## Recommendations

| Priority | Recommendation | Why it matters | Suggested validation |
|---|---|---|---|
| P1 | Improve mobile speed: compress large images, remove unused JavaScript, preload the hero image | Reduce avoidable delay on high-intent landing sessions | Repeat PSI/Lighthouse tests; monitor field LCP, INP and CLS |
| P1 | Show eligible coupons before login; defer OTP until it is required | Let shoppers understand the offer before an account step | A/B test coupon visibility and login timing |
| P2 | Match ad copy/creative to the destination product or category page | Maintain message match from click to landing | Compare landing engagement and product-view rate by campaign |
| P2 | Make return eligibility and exclusions easier to discover | Improve purchase confidence without changing policy | Usability test policy discovery; monitor return-related contacts and conversion |
| P3 | Rebalance social content while retaining creator/entertainment formats | Build on formats that performed well in the observed sample | Use a larger, consistently sampled content cohort; compare reach and engagement rates |

Impact/effort ratings in the presentation are analyst estimates, not measured outcomes. Any return-window change should be a controlled business decision after margin, fraud, reverse-logistics and customer-support review.

## Measurement plan

**Website performance**
- Field Core Web Vitals: LCP, INP and CLS
- Page weight and mobile performance by landing-page template
- Repeat tests under consistent device/network settings

**Acquisition and landing pages**
- Ad-to-landing message match
- Landing-page engagement and product-view rate
- Cost per engaged landing session, where campaign data is available

**Checkout**
- Bag-to-login and login-to-payment progression
- Coupon discovery and redemption
- Checkout completion and payment success
- First-time vs returning-customer performance

**Trust and content**
- Return-policy discovery and return-related support contacts
- Content reach, views, saves, shares and engagement rate by format
- Creator-led vs sale-led content on comparable posting windows

## 30-day action outline

- **Week 1 — Performance:** establish repeatable mobile baseline; compress images and audit unused JavaScript.
- **Week 2 — Acquisition:** audit ad-to-page message match; test campaign-specific copy and deep links.
- **Week 3 — Checkout:** prototype pre-login coupon visibility and later OTP; define experiment guardrails.
- **Week 4 — Trust and content:** improve return-policy discoverability; plan a larger content sample and creator-format tests.

## Methodology, sources and limitations

- Public sources and tools recorded in the deck: Snitch website and return-policy/checkout journey, Google PageSpeed Insights, Instagram profile/posts/reels, Meta Ad Library, Google Search, and competitor public profiles/policies.
- Observation date: **3 December 2026**. This is a one-day snapshot; search rankings, ad-library results, follower counts, page performance and policies can change.
- The Instagram sample is limited to 4 posts and 6 reels. Treat the observed pattern as directional, not proof of content causality.
- Meta Ad Library totals are keyword-search results and may include other pages' ads. Competitor totals are not necessarily directly comparable.
- The deck notes that Dennison's 100-day return window carries a ₹99 fee and excludes promotional orders; older pages may show different terms. Verify all competitor policies directly before publication or decision-making.
- Press-reported revenue/funding references are secondary reporting and are not independently audited in this project.
- No access to Snitch's internal analytics, campaign spend, conversion funnel, customer-level data or experiment results was used.
- Recommendations and impact/effort ratings are hypotheses for validation. No changes were implemented and no business lift is claimed.

## Disclaimer

This is an independent educational portfolio project. It is not commissioned, affiliated with or endorsed by Snitch. Brand names and trademarks belong to their respective owners.
