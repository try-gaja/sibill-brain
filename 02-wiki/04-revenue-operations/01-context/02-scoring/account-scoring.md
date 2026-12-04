---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-28
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-28 | status: active | trust: trusted | weight: 0.75 | source: https://sibill.com/use-cases/ · https://sibill.com/pricing/ · https://jobs.ashbyhq.com/sibill/9e622c2d-fabb-489b-b758-4179d2a4f6a4 · 05-projects/complete-your-brain/history.md -->

**How well an Italian company or accounting firm fits Sibill, from 0 to 100, read from its website, its LinkedIn page, the company register and the job boards.** The weights were built on 2026-11-28 from Sibill's 16 customer stories, its pricing tiers and its job ads, before any closed deal, and are re-derived after the first 30 closed deals, won and lost. The weights are our reading. [HYPOTHESIS]

## The rows

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | an Italian company, headquarters and bank in Italy, **10** | an Italian branch of a foreign company, **5** | no Italian entity, **0** |
| 2 | Industry | a marketing or communication agency, a hotel or a restaurant, **5** | retail, ecommerce, IT services, a startup, **3** | stock-heavy manufacturing or distribution, **0** |
| 3 | Size | 10 to 50 people, **25** | 2 to 9 people, or 51 to 150, **13** | one person, or above 250, **0** |
| 4 | Their customers | businesses invoiced with payment terms, **10** | consumers through marketplaces and payment providers, **5** | public bodies only, paid on split payment, **0** |
| 5 | The role that opens the door | an owner who writes about doing the administration, or an administrative employee hired in the last six months, **10** | an administrative employee in post, **5** | a finance team with a CFO, **0** |
| 6 | The technographic tell | two or more payment providers or marketplaces on the site's checkout or footer, Stripe, PayPal, Satispay, Amazon, **20** | one of them, **10** | none, **0** |
| 7 | Funding or momentum | incorporated or funded in the last six months, **10** | in the last twelve, **5** | older or none, **0** |
| 8 | Hiring into the function | an open ad for an administrative role naming reconciliation, prima nota or Excel, **10** | an open administrative ad of another kind, **5** | none, **0** |

For segment C, rows 3, 5 and 6 read the firm: size 3 to 20 people **25**, 21 to 50 **13**; the role is a partner who writes about AI or digital clients **10**; the tell is a job ad naming Zucchetti, TeamSystem or PROFIS for data entry **20**, a firm with no ad **10**.

## Where each row is read

| Row | Read from |
|---|---|
| Geography | the VAT number and the registered office in the site's footer, the company register |
| Industry | the ATECO code in the company register, the site's services page |
| Size | the LinkedIn headcount, the company register's employee count |
| Their customers | the site's client logos and pages, the checkout for consumers |
| The role that opens the door | the owner's LinkedIn posts, the LinkedIn profiles of the administrative staff and their start dates |
| The technographic tell | the site's checkout page and footer, the payment logos and marketplace links |
| Funding or momentum | the company register's incorporation date, funding news |
| Hiring into the function | the job boards, Indeed, LinkedIn Jobs, InfoJobs, the agencies' listings |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
