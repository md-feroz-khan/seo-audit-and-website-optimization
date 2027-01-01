# Allbirds SEO Audit — Independent Demonstration Case Study

## Project Overview

An independent website performance and SEO audit prepared as a portfolio demonstration. This is **not** an official Allbirds engagement, and no relationship with Allbirds is implied.

The case study demonstrates how to record a baseline Lighthouse assessment, interpret observed issues, prioritize technical opportunities, and define a repeatable validation process.

## Audit Context

| Audit detail | Recorded value |
|---|---|
| Audit date | 4 December 2026 |
| Audit time | 2:56 PM (GMT+6) |
| Lighthouse version | 13.6.0 |
| Device profile | Moto G Power |
| Network profile | Slow 4G |

### Lighthouse baseline

| Category | Recorded score |
|---|---:|
| Performance | 42 |
| Accessibility | 95 |
| Best Practices | 96 |
| SEO | 100 |

### Recorded performance metrics

| Metric | Recorded value |
|---|---:|
| Largest Contentful Paint (LCP) | 20.3 seconds |
| Total Blocking Time (TBT) | 1,470 milliseconds |

These are values from one recorded test run under the device and network conditions above. They are not a guarantee of the experience for every user or device.

## Key Observations

1. **Largest Contentful Paint:** The recorded LCP was 20.3 seconds. The main content/hero area was identified as a priority for investigation.
2. **Image delivery:** The hero image and image optimization were identified as opportunities for review.
3. **JavaScript execution:** Unused JavaScript was identified as an optimization opportunity.
4. **Third-party scripts:** Third-party loading and execution were identified for review.
5. **Other Lighthouse categories:** Accessibility, Best Practices, and SEO scores were recorded separately; the score alone does not establish that every page or user journey is issue-free.

## Prioritized Recommendations

| Priority | Area | Recommended investigation/action | Validation |
|---|---|---|---|
| High | LCP / hero asset | Identify the exact LCP element; review image dimensions, compression, format, and loading priority | Repeat Lighthouse and inspect LCP element |
| High | Image delivery | Serve appropriately sized responsive images and avoid oversized assets | Compare transferred image bytes and visual quality |
| High | JavaScript | Identify unused/non-critical bundles and defer or reduce only where safe | Compare TBT and main-thread activity |
| Medium | Third-party scripts | Inventory scripts and assess business necessity and loading impact | Test with comparable conditions and script diagnostics |
| Medium | Repeatability | Run repeat tests using the same device/network profile | Record multiple runs and compare consistently |

Recommendations are not evidence of implementation. No fixes or post-change performance gains are claimed in this case study.

## Method and Reproduction Notes

1. Record the tested page URL and exact test date/time.
2. Record Lighthouse version, device profile, and network profile.
3. Save the full Lighthouse report and screenshots of the score summary and relevant diagnostics.
4. Identify the LCP element and supporting diagnostics before selecting a fix.
5. Make one controlled change at a time.
6. Repeat the test under comparable conditions and retain before/after reports.
7. Report any improvement only when supported by the saved results.

## Scope and Limitations

- This write-up is based on the audit values and observations already recorded for this demonstration.
- The complete original Lighthouse report and visual evidence have not yet been attached to this repository.
- The page URL, detailed diagnostic tables, and exact script/image request evidence should be added from the original report before this case study is treated as fully evidenced.
- No implementation, ranking change, traffic growth, conversion improvement, or client result is claimed.

## Supporting Evidence

- [Visual Evidence folder](Visual-Evidence/)
- [Evidence index and upload checklist](Visual-Evidence/EVIDENCE-INDEX.md)

The evidence index is a checklist, not a substitute for the original screenshots or report. Items awaiting upload remain outstanding.

## Project Classification

**Independent demonstration project — not client work.**

## Author

**Md. Feroz Khan**  
Digital Marketing & SEO Specialist

Portfolio: https://stalwart-flan-4233ef.netlify.app/
