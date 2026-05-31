
![Banner](assets/banner.svg)

# Django Bug Fix Collection – Real-World Django Issues and Solutions

[![Cases](https://img.shields.io/badge/Verified%20Cases-8-brightgreen)](Django_Bug_Fix_Collection/ecommerce/invalid-quantity-value.md) ![Repo](https://img.shields.io/badge/Portfolio-Docs-blue) ![Status](https://img.shields.io/badge/Verified%20Projects-3-orange)

**Overview**
- **Purpose:** A curated, Markdown-only portfolio of verified bug case studies discovered in real Django projects.
- **Audience:** Engineers, reviewers, and hiring managers who want concrete examples of debugging and fixes.

**Highlights**
- **Verified:** Each case links to the exact file and snippet in the original projects.
- **Educational:** Root cause, reproduction steps, improved code, and lessons learned are provided for each case.
- **Portable:** No runnable Django app here — documentation only.

**Structure**
- **authentication:** issues from the `authentication_service` project
- **ecommerce:** issues from the `ecommerce_web` project
- **blog_api:** issues from the `blog_api` project
- **security / performance / database:** cross-cutting case categories

**Featured Cases**
- [Invalid quantity value causing 500](ecommerce/invalid-quantity-value.md)
- [Checkout crash from stale cart items](ecommerce/stale-cart-item-checkout.md)
- [CSRF vs Token auth mismatch](blog_api/csrf-token-auth-mismatch.md)

**How to verify a case**
- **Open:** the referenced file path in the original project and compare the excerpt.
- **Reproduce:** follow the reproduction steps included in the case file.

**Contributing**
- **Add a case:** Open a PR that includes only verified, reproducible issues with original-file references.
- **Format:** Keep the case template: Problem, Root cause, Original code, Improved code, Lessons.

**Contact / License**
- **Contact:** Open an issue or PR in this repo for feedback.
- **License:** Please attribute the original projects when reusing content.

**Purpose**

- Document verified bugs, weaknesses, edge-cases, security issues, and architectural problems discovered in the actual source code.
- Provide root-cause analysis, reproduction steps, implemented fixes, and lessons learned in a professional case-study format.

## Repository structure

Django_Bug_Fix_Collection/

- README.md  (this file)
- authentication/  (authentication-related cases)
- ecommerce/      (e-commerce cases)
- blog_api/       (blog API cases)
- security/       (cross-cutting security-focused cases)
- performance/    (performance-related cases)
- database/       (database integrity and reliability cases)

## How These Case Studies Were Created

- The case studies in this repository are based on real issues identified during the development and maintenance of my Django projects.

- Each case was documented after reviewing the source code, analyzing application behavior, reproducing the issue when possible, and evaluating its impact on functionality, security, reliability, or performance.

- The referenced projects are available on my GitHub profile, allowing reviewers to explore the original implementations and understand the context behind each issue and solution.ssue.


## How to Explore This Repository

Browse the categories and open individual case studies to review real-world Django issues and their solutions.

Each case includes:

* Problem description
* Root cause analysis
* Impact assessment
* Relevant code excerpts
* Improved implementation
* Lessons learned

For additional context, you can review the corresponding source code in the original project repositories available on my GitHub profile.

## Source Projects

The case studies in this repository were derived from the following Django projects:

* Authentication Service
* E-Commerce Backend System
* Blog API

These projects were developed as part of my backend development portfolio and served as the basis for the debugging, analysis, and improvement cases documented here.


## Skills demonstrated

- Django architecture and app design
- Django REST Framework debugging and API hardening
- JWT authentication and token handling
- DB transaction safety and integrity
- Payment webhook verification and secure secret handling
- Error handling, validation, and defensive programming

## Credits

All case studies are based on real issues discovered during the development and maintenance of personal Django projects.
