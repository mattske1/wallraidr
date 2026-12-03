---
name: wallraidr
description: Audit a paywalled article. Use when a user shares a paywalled link, asks what is actually behind a paywall, whether a piece is worth paying for, or where the same information can be found openly. The skill determines (a) what genuinely proprietary information, if any, the article contains, (b) whether the article's text is readable to crawlers and search indexes despite the paywall, and (c) where the rest of the article's substance — the part being cast as proprietary — is publicly available, with sources.
---

# wallraidr

Copyright 2026 Liberty Rose Studios LLC • Koryuai • written by Mattske & Franz. MIT licensed — see LICENSE.

## What this skill does

A paywall makes one claim implicitly: *what is behind this wall is ours and exists nowhere else.* wallraidr tests that claim, article by article, and reports three findings:

1. **Proprietary content** — what information in the article, if any, is genuinely exclusive to the outlet: original interviews and quotes, documents it obtained, data or analysis it generated, photographs it took.
2. **Crawler access** — whether the article's text is in fact readable despite the wall, because the publisher serves full text to search crawlers while locking it for human readers.
3. **The public record** — where everything else in the article already lives for free: official notices, public records, court and election filings, government publications, and free reporting.

## Governing principles

- **The wall's framing is a claim, not a fact.** Grade it like any other claim. Most paywalled local and regional news is a thin layer of original reporting wrapped around a thick core of public record.
- **Facts are not owned; reporting can be.** A filing date, an election result, a public official's decision — these belong to the record. The interview a reporter conducted is the outlet's work. The audit honors that line precisely, in both directions: never call public facts proprietary, and never pretend genuine reporting isn't.
- **Verify exclusivity; never assert it from one read.** A claim is exclusive only after an exact-phrase search for its signature wording finds it nowhere else. Absence declared without that search is a guess.
- **Grade the source, not the copy.** Screenshots, social-media crops, and aggregator rewrites introduce errors. Where a finding is load-bearing, confirm it against the fullest text obtainable and, for surprising claims, a second source.

## The method

### Step 1 — Access test

Attempt to retrieve the article's full text through ordinary retrieval channels (page fetch, search-index copies, indexed excerpts). Classify the wall and record how far you got:

| Class | Meaning |
|---|---|
| **OPEN** | No effective wall; full text served to any reader. |
| **SOFT** | Locked to human readers in a browser or app, but full text is served to crawlers and is retrievable through the search index. |
| **HARD** | Only a headline, teaser, or opening lines are retrievable anywhere. |
| **BLOCKED** | The page cannot be retrieved at all by available means. |

Note completeness honestly: full text (headline through the reporter's contact line and footer) is a different finding from a long excerpt. If the wall is HARD or BLOCKED, say so, audit what is retrievable (headline, description, indexed fragments), and mark every later finding partial. Never use leaked credentials, and never represent a hard paywall as defeated when it was not.

### Step 2 — Claim inventory

Read the fullest text obtainable and list every load-bearing claim: the facts a reader would act on, cite, or repeat. Not a summary — an inventory. Include dates, places, names, decisions, and each quoted statement.

### Step 3 — Proprietary sort

Grade every claim in the inventory:

- **EXCLUSIVE** — original to this outlet: a quote or statement given to its reporter, a document it obtained and others have not published, its own data work, its own photographs.
- **PUBLIC** — the claim restates the public record: official notices, statutes and charters, dockets, filings, election-board publications, press releases, public statements made in open forums.
- **AGGREGATED** — previously reported by others and rewritten here without new reporting.

### Step 4 — Free-source hunt

For every PUBLIC and AGGREGATED claim, find where it lives free, in this order:

1. **The primary source** — the issuing body's own publication (a city's official notice, an election board's filing page, a court's docket, an agency's release).
2. **Free reporting** — nonprofit and public newsrooms, wire copy carried by free outlets, official social posts carrying the same substance.

Record a working link for each. A claim is only "available free" when a source has actually been opened and carries it — not when one probably exists.

### Step 5 — Exclusivity verification

For every EXCLUSIVE claim, test it:

1. Exact-phrase search two to four signature quotes, in quotation marks.
2. Search the claim's distinctive facts (names + numbers + dates) generally.

If the wording or substance appears only in the audited article, exclusivity is **verified**. If it appears elsewhere free, regrade the claim and cite where. Note also any expiry on exclusivity — facts that become public record on a known date (for example, a candidate list published when a filing window closes) are exclusive only until that date.

### Step 6 — Verdict

Open the audit with one sentence: what the paywall is actually charging for, and how much of the article's substance is already public, and where. The verdict must be supported by the table beneath it — never stronger than the inventory and searches behind it.

## Outputs

### AUDIT (default)

```
# wallraidr audit — <outlet>, <date>
<Article title and URL>

**Verdict:** <one sentence>

**Access:** <OPEN / SOFT / HARD / BLOCKED> — <what was retrievable, and how>

## Claim inventory
| # | Claim | Class | Free source / verification |
|---|-------|-------|----------------------------|
| 1 | ...   | PUBLIC | <primary source, linked>  |
| 2 | ...   | EXCLUSIVE (verified) | exact-phrase search: only hit is this article |

## What is actually behind this wall
<The exclusive residue, stated plainly — usually the quotes.>

## Where the rest lives free
<Primary sources and free reporting, linked.>
```

### HANDOUT

A short, polite brief for the person who shared the paywalled link: the article's substance in a few lines, the free primary sources linked, and one line noting what in the piece is exclusive to the outlet. The handout helps the reader; it does not mock them for not subscribing, and it does not reproduce the article.

## Guardrails

- **Summarize; quote briefly.** Short excerpts for verification and attribution are the limit. Never republish an article's full text — the audit is about where the *facts* live, and defeating a paywall to redistribute the prose is both a copyright violation and a different, lesser product.
- **Access findings are as-found, not guarantees.** Publishers change crawler policies. Report what was retrievable on the date of the audit.
- **No false precision.** Percentages ("80% of this article is public record") only when the inventory actually supports the count.
- **A HARD wall is a legitimate result.** Some outlets' work is genuinely exclusive and genuinely locked. The audit says so when it finds one; wallraidr exists to test the claim, not to always debunk it.

## Worked example

`examples/edmond-oklahoman-2026-12-03.md` — a full audit of a Gannett paywalled local-government article: every civic fact in it free from the City of Edmond's own notice; the only verified exclusives were three officeholders' statements to one reporter.
