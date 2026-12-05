# MB-500 prep – chat summary (2026-12-05)

Paste this file into a new Claude chat to continue where we left off.

## Goal
Ritik is a D365 F&O X++ technical consultant preparing for **MB-500: Finance and Operations Apps Developer** (earns Finance and Operations Apps Developer Associate).

## Key facts found
- MB-500 is the right certification to start with. MB-300 is retired (Feb 2024), so MB-500 alone earns the cert.
- MB-700 (Solution Architect) retired 30 June 2026.
- Real exam: ~40–60 questions, ~100 min, pass 700/1000, Microsoft Learn open during the exam, yearly free renewal.
- Question types: single, multiple, drag/order, hotspot/code completion, Yes/No series, case study (sections lock once submitted).

## What was built
- Practice exam (55 ORIGINAL questions, not real exam questions – those are under NDA):
  - Live site: https://ritik-2a.github.io/mb500-practice-exam/
  - Repo: https://github.com/ritik-2a/mb500-practice-exam (public, GitHub Pages from `main`)
  - Local folder: `c:\Users\ritik\Documents\icdd\mb500-practice-exam\` (`index.html`, `MB-500_Practice_Exam.txt`, `README.md`)
- GitHub CLI on this PC is logged in as `ritik-2a`.

## Practice result (first attempt)
**874 / 1000 – Pass**, 38:14 used.

| Area | Score |
|---|---|
| Plan architecture and solution design | 5/6 · 83% |
| Apply developer tools | 6/6 · 100% |
| Design and develop AOT elements | 8/8 · 100% |
| Develop and test code | 7.1/10 · 71% (weak, highest weight) |
| Implement reporting | 6/6 · 100% |
| Integrate and manage data solutions | 7/7 · 100% |
| Implement security and optimize performance | 6/7 · 86% |
| Case study | 3/5 · 60% (weak) |

## Study plan
1. **Develop and test code**: CoC rules ([Replaceable]/[Hookable]/[Wrappable], private methods not wrappable, form/datasource wrapping); DataEventType handlers + ValidateEventArgs; tts nesting, catchable exceptions in transactions, retry; when set-based ops fall back to row-by-row and skipDataMethods/skipEvents; SysOperation (contract/service/controller, UI builder); SysTest. Hands-on in dev VM.
2. **Case studies**: read questions first, check every requirement; know Business events vs Recurring integrations vs Dual-write vs Virtual entities vs OData vs Custom services; roles/duties/privileges vs XDS.
3. Re-read explanations for missed questions; take Microsoft's free MB-500 practice assessment; book when 80%+.

## Next step offered
Build a harder **Exam 2** (more Develop-and-test-code questions, two case studies) and add it to the same GitHub site.
