# Snitch Digital Marketing Audit

**Prepared by:** Adarsh Kumar  
**Audit snapshot:** 3 December 2026  
**Project area:** Digital Marketing, Growth Strategy, CRO & Product Analytics  
**Project type:** Independent public-data audit

## Audit question

Snitch appears effective at generating attention through social and creator-led content. How well does the post-click experience support product discovery, trust and checkout?

This project reviews the public-facing customer journey across mobile website performance, product discovery, checkout and returns, Instagram content, paid-ad visibility, search presence and selected competitors. It turns observations into prioritized, testable recommendations.

> **Evidence note:** This is a dated public-data snapshot, not an internal Snitch performance audit. No internal analytics, ad spend, customer-level data, or experiment results were available. Recommendations are hypotheses, not proven causes of conversion loss.

## Explore the project

- [Open the interactive audit dashboard](./index.html)
- [Review methodology and limitations](#method-and-limitations)
- [Review recommendations and 30-day action plan](#prioritized-recommendations)

## Executive summary

1. **Attention:** The sampled public Instagram profile showed approximately 1.4M followers. The highest-viewed reel in the six-reel sample had approximately 937K views.
2. **Mobile performance:** The recorded PageSpeed mobile performance score was 43/100. The audit snapshot recorded field LCP at 4.2 seconds and a failed Core Web Vitals assessment.
3. **Checkout and trust:** The tested public journey showed login gates around coupons and checkout, while return-policy details required additional discovery.

These findings indicate potential opportunities to improve the experience after an ad click. They do not prove a conversion or revenue impact.

## Key findings

### Social and creator content
- The Instagram review covered a small sample of four posts and six reels.
- Entertainment and creator-led reels in the sample had higher observed views than the sampled sale/brand reels.
- At least five of twelve recent grid posts appeared sale-led at the time of observation.
- The sample is too small to generalize to all account content or infer causality.

### Mobile website
- Recorded mobile PageSpeed score: 43/100.
- Recorded accessibility score: 87/100.
- Recorded best-practices score: 96/100.
- Recorded SEO score: 100/100.
- Field LCP snapshot: 4.2 seconds; Core Web Vitals assessment failed.
- A separate 30.5-second lab LCP was recorded under a throttled slow-4G/low-end-phone simulation. The 4.2-second field figure is the representative real-user metric quoted in this audit.

### Checkout and returns
- The tested journey showed coupon access and checkout behind a mobile-number login.
- The product-page return information was not immediately prominent in the observed journey.
- These are observations from a limited public walkthrough, not evidence that users abandon because of these steps.

### Ads, search and competitors
- Meta Ad Library keyword totals and Google Shopping placements are volatile snapshots.
- Keyword result totals are not necessarily unique live campaigns and may include other pages.
- Competitor metrics were collected from public profiles and search observations; methods and samples are not perfectly comparable.

## Prioritized recommendations

| Priority | Recommendation | Why test it | Suggested measurement |
|---|---|---|---|
| P1 | Improve mobile speed | Reduce loading friction on paid landing traffic | Field LCP, INP, CLS, page weight |
| P1 | Test a later login gate | Check whether earlier coupon visibility improves checkout progression | Bag-to-login, login-to-payment, checkout completion |
| P2 | Match ad creative and landing page | Maintain message continuity after the click | Landing engagement, product-view rate, campaign conversion |
| P2 | Make return-policy information easier to discover | Improve confidence before purchase | Policy engagement, return-related contacts, conversion by cohort |
| P3 | Test a more balanced content mix | Evaluate creator/entertainment formats against sales-led posts | Reach, saves, shares, product clicks by format |

Impact and effort ratings are analyst estimates. No recommendations have been implemented in this project.

## 30-day validation roadmap

| Period | Workstream | Actions | Measurement |
|---|---|---|---|
| Week 1 | Mobile speed | Compress images, review unused JavaScript, preload the hero image, repeat PageSpeed tests consistently | Field LCP, INP, CLS |
| Week 2 | Ads | Match creative, copy and landing page; test product/category deep links | Landing engagement, product-view rate |
| Week 3 | Checkout | Test coupon visibility before login and a later OTP prompt | Checkout completion, payment success |
| Week 4 | Trust and content | Improve return-policy discoverability; run a structured content-format test | Return-related contacts, engagement by format |

All targets should be finalized with first-party data and operational teams before implementation.

## Project files

| File | Purpose |
|---|---|
| index.html | Responsive interactive dashboard with public snapshot metrics, journey map, recommendations and measurement plan |
| README.md | Project context, findings, recommendations, methodology and limitations |

The PDF and editable PowerPoint versions are maintained separately in the project owner's ChatGPT Library. They are not stored in this GitHub repository at present; the dashboard therefore does not link to missing repository assets.

## Method and limitations

- Public sources reviewed included the Snitch website and policy/checkout journey, PageSpeed Insights, Instagram, Meta Ad Library, Google Search and selected competitor public profiles/policies.
- Observations were recorded on 3 December 2026. This is a one-day snapshot and may become stale.
- Instagram analysis covers only four posts and six reels. Do not generalize it to the entire account.
- Ad Library keyword totals may include other pages' ads; competitor totals are not necessarily comparable.
- Return-policy details have eligibility rules and exclusions. Verify current terms on official sites before relying on them.
- No internal Snitch analytics, ad spend, customer-level data or experiment outcomes were available.
- No conversion lift, revenue impact, or causal effect is claimed.

## Interview explanation

"I audited Snitch's public digital journey from social discovery to mobile checkout. I reviewed a small sample of Instagram content, mobile PageSpeed performance, the public product and checkout flow, return-policy discoverability, ad visibility and selected competitors. I then prioritized testable improvements around mobile speed, login friction, ad-to-landing-page consistency and trust. Since I did not have internal analytics, I treated the recommendations as hypotheses and proposed the metrics needed to validate them."

## Disclaimer

This is an independent educational portfolio project. It is not commissioned by, affiliated with, endorsed by, or based on confidential information from Snitch. Brand names and trademarks belong to their respective owners.
