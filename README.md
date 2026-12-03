# wallraidr

**Every paywall makes a claim: *what's behind here is ours and exists nowhere else.* wallraidr checks.**

Give an agent a paywalled article and it returns an audit answering three questions:

1. **What proprietary information, if any, is actually in this article?** Original interviews, quotes, documents, and data the outlet genuinely produced — separated from everything else.
2. **Can the crawler read it anyway?** Many publishers lock articles for human readers while serving the full text to search engines. wallraidr classifies the wall: OPEN, SOFT, HARD, or BLOCKED.
3. **Where does the rest live for free?** The public record the article is built on — official notices, filings, dockets, government publications, free reporting — located and linked.

## The method, in six steps

1. **Access test** — retrieve the fullest text obtainable; classify the wall.
2. **Claim inventory** — every load-bearing fact in the piece, listed.
3. **Proprietary sort** — each claim graded EXCLUSIVE, PUBLIC, or AGGREGATED.
4. **Free-source hunt** — the primary source for every public claim, opened and linked.
5. **Exclusivity verification** — exact-phrase searches on the article's signature quotes. Exclusive only if it exists nowhere else.
6. **Verdict** — one sentence: what the paywall is actually charging for.

Outputs come in two forms: the full **AUDIT**, and the **HANDOUT** — a short, polite brief for whoever sent you the paywalled link, with the substance and the free sources.

## Worked example

[`examples/edmond-oklahoman-2026-12-03.md`](examples/edmond-oklahoman-2026-12-03.md) — *The Oklahoman*, Dec. 3, 2026: an Edmond city-election preview. Every actionable fact in it (seats, filing dates, eligibility) is published free by the City of Edmond itself. The wall class was SOFT — the full text is served to crawlers. The only verified proprietary content: statements from three officeholders, given to one reporter, confirmed by exact-phrase search to exist nowhere else. And even that exclusivity expires on Dec. 9, when the filing window closes and the candidate list becomes public record.

## Use it

Drop `SKILL.md` into any agent that supports skills and hand it a paywalled link. The skill instructs the agent through the method, the grading, and the guardrails.

**No agent? No tools?** Use [`PROMPT.md`](PROMPT.md): a copy-paste prompt that runs wallraidr's analysis half — claim inventory and proprietary sort — in any plain chatbot window, with access honestly marked NOT TESTED, exclusivity stamped UNVERIFIED, and invented links banned. The verification steps need web tools; the prompt says so instead of faking them.

## Guardrails

wallraidr summarizes and quotes briefly for verification — it never republishes full article text. It reports crawler access as found on the day of the audit, uses no leaked credentials, and treats a genuinely hard paywall with genuinely exclusive reporting as a legitimate finding. Testing the claim is the product; always debunking it is not.

## License

MIT — see [LICENSE](LICENSE).

Copyright 2026 Liberty Rose Studios LLC • Koryuai • written by Mattske & Franz
