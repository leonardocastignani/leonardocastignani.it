---
title: "How I Use AI for Code Review (Without Delegating Judgment)"
description: "My workflow for using an AI assistant as a second pair of eyes in code review: git diff, input validation, accessibility, and where I say no."
cardDescription: "How I use AI to review git diffs, input validation, and accessibility without delegating architectural judgment."
pubDate: "2026-12-07"
updatedDate: "2026-12-07"
heroImage: "/blog/ai-code-review-flusso-lavoro-qualita-codice-italia.webp"
imageAlt: "AI-assisted code review flow covering git diff, input validation, and WCAG accessibility checks with final human oversight."
imageTitle: "AI Code Review: Workflow and Code Quality"
imageCaption: "How to bring AI into git diff, security, and accessibility reviews while keeping architectural judgment human."
tags: ["ai-innovazione", "sviluppo-software-qualita", "privacy-sicurezza"]
lang: "en"
alternateSlug: "ai-code-review-flusso-lavoro-qualita-codice-software"
faqs:
  - question: "How do you use AI for code review without getting shallow feedback?"
    answer: "Feed the assistant only the git diff of the changes you just wrote and tell it to ignore style and look for edge cases, try/catch blocks that hide errors, and debug leftovers. On whole files and without a precise goal, the answers are almost always generic."
  - question: "When should you ignore AI suggestions during a code review?"
    answer: "When it proposes needless abstractions that add technical debt, when it flags client business rules as redundant that only you know about, and when it suggests outdated or nonexistent APIs, which you should always verify against the compiler, the build, and the official documentation."
  - question: "Do you build custom software with strict code quality controls for clients?"
    answer: "Yes. Operating from Civitanova Marche, Italy, I build business websites, e-commerce stores, and custom software in Astro and TypeScript, with AI-assisted code review that I always approve myself. Italian and international clients get software that is secure, accessible, and easy to maintain."
---

Anyone working as a freelance developer or independent consultant knows a structural limitation of solo work: there is no senior colleague sitting at the next desk ready to review every Pull Request before deployment. When you work alone on a client's codebase, the risk of developing "context blindness" after staring at the same file for hours is remarkably high.

Over the past few years, I have permanently integrated an AI assistant (in my case, Claude) into my quality assurance process. I do not use it to blindly generate entire applications, as happens with [vibe coding](/en/blog/vibe-coding-ai-limits-software-development-italy/), but as a **tireless second pair of eyes** before every meaningful commit. One foundational rule remains non-negotiable: AI flags and suggests, while architectural judgment and final sign-off remain 100% human - the same principle I state in the [AI section of my Privacy Policy](/en/privacy-policy/#ai-transparency).

**In short:** I give the assistant only the `git diff` of the changes I just wrote, with a precise prompt, and ask it to look for edge cases, silent errors, unvalidated input, and accessibility problems. I discard whatever complicates the code or ignores client rules, and I verify everything with the build and the official documentation.

## 1. Targeted `git diff` Review Before Committing
Asking a language model to *"Check this 600-line file and tell me if it looks good"* almost always yields shallow observations or pointless stylistic nitpicks. To get genuinely useful feedback, I strictly narrow the scope down to the exact changes I just wrote.

Before wrapping up a feature, I extract the diff with `git diff --staged` (the changes already staged; without `--staged` you get the ones not yet added) and feed it to the assistant with a tightly scoped prompt:

```text
Review only this git diff. Ignore style and formatting.
Look for: edge cases, try/catch blocks that hide errors,
debug console.log calls, and hardcoded values.
For each issue give the file, the line, and the reason.
If you find nothing, say so instead of inventing suggestions.
```

The last line matters more than it seems: without it, a model tends to always produce some observation, even when none is needed. I keep it focused on three categories:
* **Edge cases:** what happens if an array arrives empty, a string contains unexpected special characters, or an external API call times out?
* **Silent error handling:** are there `try/catch` blocks swallowing exceptions without logging them or returning a consistent state to the UI?
* **Development leftovers:** temporary variables, forgotten `console.log` statements, or hardcoded test conditions.

## 2. Security and Input Validation Audit
On client projects with Astro SSR API endpoints or form handlers that accept external input, I use AI to simulate the perspective of a security reviewer. I explicitly ask it to look for ways to break or abuse that specific route.

For instance, on an endpoint receiving a JSON payload, I verify alongside the AI that **Zod** validation covers every field properly, that no sensitive internal details leak inside error responses sent back to the client, and that authorization checks always run server-side prior to any database mutation: the *Broken Access Control* issue I explain in my [OWASP Top 10 guide](/en/blog/owasp-top-10-vulnerabilities-corporate-website-security/). Now and then the AI immediately spots an unvalidated optional parameter that slipped through during the initial implementation.

A note of honesty: this site is static and has no endpoints of that kind (the contact form goes through Netlify Forms). Here Zod works elsewhere: it validates article frontmatter at build time.

## What Not to Paste Into the Assistant: Secrets and Client Data
A diff can contain more than it seems. Before sharing it with an external service, clean up the material:
* **Secrets:** API keys, tokens, passwords, and `.env` files must never end up in a prompt.
* **Personal data:** names, emails, or real records in fixtures and logs should be replaced with fake data, also for [GDPR compliance](/en/blog/gdpr-2026-website-compliance-guide-italy/) reasons.
* **Contract and confidentiality:** check whether the client agreement or an NDA restricts third-party tools on their code, and verify in the service settings how submitted data is stored and used.

## 3. Six-Month Readability and Maintainability Check
Code is read far more often than it is written. When I reopen a repository six months after launch to add a feature requested by a client, I need to understand what every module does at a glance without deciphering riddles.

I use AI as an "outside reader": I share a newly finished module and ask it to summarize what the code does in three sentences. If the assistant misinterprets the intent of a function or struggles to trace its logic, that is a clear signal that variable names are ambiguous or the function is juggling too many responsibilities at once. It serves as an instant litmus test for self-documenting code, in line with the principles of [clean code](/en/blog/clean-code-benefits-enterprise-software-open-source/).

## 4. Accessibility and Semantic HTML Spot-Check
In frontend work, it is easy to focus heavily on visual layout and overlook an `aria-label` on an icon-only button, a proper `<label>` association on an `<input>`, or incomplete keyboard navigation inside a modal. Running the markup of an Astro component through a targeted accessibility (WCAG) check catches these oversights in seconds.

It is the kind of detail I worked on for this site too: in the [v2.0.0 release](/en/blog/light-theme-astro-7-tailwind-4-changelog-v2-0-0/) I made the `aria-label` attributes of the language switcher and other header controls more explicit. The bigger picture is in my [guide to accessible web development](/en/blog/accessible-web-development-a11y-standards/).

## Where I Say "No" to the AI: The Human Filter
The most critical part of this workflow is not what I accept from the AI, but **what I reject**. Passively applying every refactoring suggestion is the fastest way to degrade a clean codebase. There are three areas where I routinely override the model's advice:

1. **Compulsive over-engineering:** LLMs have a strong bias toward turning a clean, readable 20-line function into three abstract classes, a Factory pattern, and two interface files "for future extensibility." In the real world of SME software, unrequested complexity is pure technical debt. If code is clear, direct, and solves the problem cleanly, it does not need extra layers.
2. **Blindness to business rules:** AI does not sit in client discovery calls. If the codebase contains a seemingly odd check on a tax ID format or a specific rounding rule tied to a client's legacy ERP system, the assistant might flag it as "redundant logic" and suggest removing it. Only someone who understands the client's business domain knows why that line exists. It has happened with my own rules too: while working on this blog, the assistant inferred from the data that every article should have at most two tags, because none had more. The real rule, which only I knew, was different: three.
3. **Hallucinated or outdated APIs:** models still occasionally suggest TypeScript compiler flags or Astro directives that belong to older releases or never existed in the first place. Every proposed change is verified against the compiler, the build, and the official documentation.

## A Real Example From This Site
When I asked the assistant to compare what I write in my articles with this site's code, it found two real problems: the header language switcher ignored `alternateSlug` and always sent visitors to the generic blog listing instead of the article's translation, and every article jumped from H1 to H3, so in the table of contents each entry was shown as an indented sub-item. I verified both in the code myself before fixing them.

The basic technical check, on the other hand, stays deterministic. `astro check` reports 0 errors and the build fails publication if, for example, a `description` exceeds 160 characters. I do not have an automated test suite though: for a static site with no application logic, the gate that matters is the build. Where application logic exists, tests remain indispensable, as I explain in [Testing & Debugging](/en/blog/software-testing-debugging-business-stability/).

## Conclusion
Integrating artificial intelligence into code review is not about paying less attention - it is about raising the baseline quality of what gets shipped. AI is a remarkable tool for catching mechanical oversights and blind spots, yet the accountability for delivering a stable, secure infrastructure aligned with real business goals cannot be outsourced to any algorithm.
