# Allbirds SEO Audit Case Study

## Project Overview

An independent SEO audit and website performance analysis project documenting technical SEO observations and performance optimization opportunities.

The purpose of this case study is to demonstrate an evidence-led audit process: recording a Lighthouse assessment, identifying observed issues, and outlining practical recommendations. It does not represent work commissioned by Allbirds.

## Audit Summary

| Audit detail | Recorded value |
|---|---|
| Audit date | 4 December 2026 |
| Audit time | 2:56 PM (GMT+6) |
| Tool version | Google Lighthouse 13.6.0 |
| Device profile | Moto G Power |
| Network profile | Slow 4G |

### Lighthouse scores

| Category | Score |
|---|---:|
| Performance | 42 |
| Accessibility | 95 |
| Best Practices | 96 |
| SEO | 100 |

### Recorded performance metrics

- Largest Contentful Paint (LCP): 20.3 seconds
- Total Blocking Time (TBT): 1,470 milliseconds

These values describe the recorded audit run and should be interpreted in the context of its device and network simulation.

## Key Findings

The recorded review highlighted the following areas for investigation:

- **Largest Contentful Paint:** The recorded LCP was 20.3 seconds, indicating that the main page content took a long time to render in this test.
- **Hero image and image delivery:** The hero image and image optimization were identified as areas to review.
- **JavaScript:** Unused JavaScript was identified as an optimization opportunity.
- **Third-party scripts:** Third-party script loading was identified for review because it can affect page loading and execution.

The findings above are observations from the recorded assessment, not claims that the issues have since been fixed.

## Recommended Actions

The following are recommendations only; implementation and post-change validation have not been claimed.

1. **Prioritize the LCP element:** Inspect the hero/LCP image and its loading priority. Optimize its dimensions and file size, and use an appropriately sized modern image format where supported.
2. **Improve image delivery:** Provide responsive image sizes and avoid transferring unnecessarily large image files.
3. **Review JavaScript usage:** Identify unused or non-critical JavaScript and consider removing, reducing, or deferring it where safe.
4. **Audit third-party scripts:** Review whether each third-party script is necessary and whether non-critical scripts can be delayed.
5. **Re-test after changes:** Repeat Lighthouse tests under comparable conditions and compare the results before reporting any improvement.

## Audit Scope

- Website performance assessment
- Lighthouse score and metric review
- Core Web Vitals-related observation (including LCP)
- Image delivery and optimization opportunities
- JavaScript optimization opportunities
- Third-party script review
- Technical SEO assessment

## Tools Referenced

- Google Lighthouse
- Google PageSpeed Insights
- SEO audit research

## Supporting Evidence

- [Visual Evidence folder](Visual-Evidence/)
- [Evidence Index and upload checklist](Visual-Evidence/EVIDENCE-INDEX.md)

The evidence index identifies the supporting screenshots and audit files intended for upload. Items marked as awaiting upload are not yet included in this repository.

## Project Type and Disclosure

**Independent demonstration project.** This is not an official Allbirds client engagement. The audit observations and recommendations are presented for portfolio demonstration. No implementation or verified performance improvement is claimed.

## Author

**Md. Feroz Khan**  
Digital Marketer & SEO Specialist

Portfolio: https://stalwart-flan-4233ef.netlify.app/
