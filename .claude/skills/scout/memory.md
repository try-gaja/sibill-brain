---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-28 | company | home, product pages, pricing, partner, customer stories, legal notes, terms, news posts | curl -sL raw HTML: WordPress, server-rendered, about 100 fetches | none |
| 2026-11-28 | company | founders' profiles, press, funding, podcasts, the Swan licence | Exa search and fetch; Firecrawl scrape of Trustpilot | the LinkedIn company page returned a data-provider record; the Notion press kit titles only, noindex |
| 2026-11-28 | competitors | the three sites, pricing pages, rivals' pages on Sibill, Qonto pricing with both tabs | curl -sL raw HTML, 29 reads | agicap.com/it/tariffe/ a JavaScript shell to curl; plino.it an SSL error; Zucchetti Bank Monitor 404 |
| 2026-11-28 | competitors | Capterra, G2, Trustpilot, job ads, the Fatture in Cloud price page | Exa search, 10, and one fetch; Firecrawl one scrape of the Agicap price form | G2 403 to curl |
| 2026-11-28 | audience | customer stories, pricing, Sibill's job ads through the Ashby JSON API | curl -sL raw HTML, 23 reads; Exa 6 searches and 2 fetches for job ads, press and customers' homes | hanami.it an SSL error; jungler.it a parked page; two story slugs 404, the real ones elpael and risparmia-10-ore-al-mese-con-sibill |
| 2026-11-28 | voice | stylesheet, logo, press kit files, founders' posts | curl -sL, 15 reads and 3 downloads; Notion public API, 11 calls, for the press kit toggles and signed file links; Firecrawl one branding scrape; Exa 7 searches | /conti-aziendali/ and two blog category paths 404; the LinkedIn company page unread; the social channels returned no text |
| 2026-11-28 | audience deep | job ads, seller forums, sector surveys, regulators | Exa 11 searches and 3 fetches; Firecrawl 7 searches; curl 7 | normattiva and gazzettaufficiale no response to curl; two regulator pages 404; Reddit excerpts only |
| 2026-11-28 | narrative | claims, tools, guides, reviews, interviews; the Meta and LinkedIn Ad Libraries | curl 31; Exa 8 searches and 1 fetch; Firecrawl 3 scrapes, G2 answered; both ad libraries in Chrome, Playwright held by another chat | Firecrawl DNS errors on recensioni.sibill.com and fisco.ai.sibill.com, Exa read both; the LinkedIn keyword search an error page |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
