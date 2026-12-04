---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[01-foundations/01-identity/identity.md]]

- [ ] Is the team more than 140 people, as the press kit's boilerplate says?
- [ ] Are the 5,000 customers on the site companies and accounting firms counted together?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Is Dario Prencipe's title today Chief of Technical Staff, as his LinkedIn headline reads?
- [ ] How much did the seed round of 2022-05 raise, and who led it?

### [[01-foundations/03-offer/packaging.md]]

- [ ] Is Sibill Contabilità priced by the number of client ledgers the firm keeps?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Are the account and the cards included in every plan, with no monthly fee of their own?
- [ ] Is the yearly contract renewed at the list price of the company's revenue band?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Are agencies and hotels and restaurants still more than 70% of your customers?
- [ ] Does the outbound team sell the same plans to companies of €10M to €100M?

### [[01-foundations/02-audience/02-segments/02-invoices-and-movements-matched-by-hand.md]]

- [ ] Is the administrative employee matching by hand the account you win most often?

### [[01-foundations/02-audience/02-segments/03-the-accounting-firm-that-books-by-hand.md]]

- [ ] Are the 300 firms on Sibill Contabilità mostly firms of 3 to 20 people?

### [[02-wiki/04-revenue-operations/01-context/02-scoring/account-scoring.md]]

- [ ] Do your best customers collect through two or more payment providers or marketplaces?

### [[02-wiki/01-product-marketing/01-context/02-personas/business-owner/profile.md]]

- [ ] The business owner is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/administrative-employee/profile.md]]

- [ ] The administrative employee is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/accounting-firm-partner/profile.md]]

- [ ] The accounting firm partner is our reading of who buys: is it right, and what would you change?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Is "fino al 90%" of time saved measured on a sample of your customers?
- [ ] Is the 5 to 8 hours a week from a survey of customers, and of how many?

### [[02-wiki/01-product-marketing/01-context/04-competitive/alternatives.md]]

- [ ] Should we research other competitors by name, beyond Agicap, Qonto and TeamSystem?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
