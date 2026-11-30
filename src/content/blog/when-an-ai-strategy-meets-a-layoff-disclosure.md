---
title: "When an AI Strategy Meets a Layoff Disclosure"
date: 2026-11-30
description: "Nine of eleven selected Item 2.05 filings named AI as an investment or strategic priority; none explicitly stated a realized reduction in staffing needs or that AI performs affected employees' former work. The pre-registered results, with methods and limitations."
author: Dale Joseph
---

Last week I made a specific promise. In *What Companies Actually Disclose About AI in Layoffs*, I published the questions and the predictions before coding any prospective filing — and I told you the coded counts would come back here to be compared against them, with disagreements preserved rather than silently overwritten. This is that return.

One point of order before the numbers. The Cisco case was examined as a pilot before the predictions were recorded; the predictions were then fixed before any of the remaining eleven filings were coded. So the prediction column is genuinely prospective for the eleven — the pilot sits outside it.

| Classification | Predicted | Result | Difference |
|---|---:|---:|---:|
| G — AI named as an investment or strategic priority | 5 | 9 of 11 | +4 |
| H — an explicit AI-attributed realized reduction in staffing needs | 2 | 0 of 11 | −2 |
| I — an explicit statement of realized task substitution by AI for work previously performed by affected employees | 0 | 0 of 11 | 0 |

The eleven filings are a selected, nonrepresentative cohort drawn from a secondary tally; these counts describe this particular set of disclosures and are not estimates for employers generally.

Only I landed where it was predicted. G and H differ from their predictions in opposite directions — G above, H below — and that divergence is the whole story, so I will spend this essay on it rather than on the classification that came out where expected.

Two things have to be said before the numbers mean anything.

First, two of the nine G classifications were not settled by the coders. Freshworks and Cloudflare each said something about AI that one coder read as naming AI a strategic priority and the other read as falling short of that. Each was resolved as Explicit by human adjudication, on the strategic-priority branch of the rule — the sections name AI as an objective of the restructuring plan, not as a specific spending commitment. I am flagging those two rather than letting them disappear into the "9", because the promise was to preserve disagreement, not to average it away.

Second, the zero in H is the result under the registered realized-outcome threshold. That threshold was not "the company mentions AI and announces layoffs." It was narrower: H requires an explicit AI-attributed realized reduction in staffing needs, not a mere anticipated one. Three of the eleven sections — Pegasystems, Freshworks, and Cloudflare — tie AI directly to a restructuring plan that carries workforce reductions. All three were adjudicated, and all three were resolved as Absent from section, because none states that realized reduction. A broader rule — one that counted an AI-related restructuring rationale as sufficient — could classify those three sections differently. That alternative analysis was not conducted, and I am not going to assign it a result it never earned.

Now the part that matters most.

A zero in H does not establish that AI had no effect on any of these workforces. It does not establish avoidance, concealment, or that the companies never said anything about AI and jobs anywhere. It establishes only that, in the specific section we examined, the specific statement we were looking for was not there. "Absent from section" is a finding about a defined document, not a finding about a company's entire public record — and it is certainly not evidence that the underlying event did not occur. A company can pursue AI and reduce its workforce in the same plan and still never write down, in that particular filing, the realized attribution the rule required.

That distinction is the same one this investigation has been trying to hold from the start. A company *asserts* something in a disclosure; its *records* support something, or fail to; and an independent reviewer can *verify* something, or decline to. Those are three different questions. This study has completed a bounded examination of the first. It has not answered the other two. The result is a documented boundary in what these disclosures say — not a proof of displacement, and not a proof of concealment.

Which is exactly what a pre-registered check is supposed to deliver: a result you can hold against a method committed to in advance, whether the result is the one the prediction expected or not.

## Methods and limitations

### Nature of the work

This was a sequential, guided human–AI pilot. A human research lead directed the work and made every adjudication; the coding was performed by two AI coders, one filing at a time, in a fixed order. The coding passes were intended to keep the two coders' classifications separate — each coder coded the same frozen text without seeing the other coder's output. That separation was qualified, not unqualified: Coder A had set up the workbook and coded the Cisco pilot before the prospective coding began, and each coder carried its own earlier codes forward in memory as it moved through the sequence. The specific integrity qualifications are recorded below.

### Source boundary

The unit of analysis was the Item 2.05 section ("Costs Associated with Exit or Disposal Activities") of each filing, not the company's entire public record. Statements elsewhere in a filing — a press-release exhibit, another item, a different document — were outside the boundary. "Absent from section" means only that the examined section did not make the statement.

### Cohort and pilot

The cohort originated in a secondary tally of twelve companies associated with AI-related workforce reductions. Eleven were prospective; Cisco was examined as a pilot before the predictions were recorded, and the predictions preceded coding of the eleven. Cisco is excluded from the prospective results. This is a selected cohort, not a representative sample; no generalization to all employers or all Item 2.05 disclosures is intended.

### Coding and adjudication

Two coders applied the registered protocol (G, H, I; each Explicit, Absent from section, or Unclear), with their classifications kept separate. Five cells were in dispute; each was resolved by additive human adjudication, with the original coder classifications preserved unchanged:

- Pegasystems H, Freshworks H, Cloudflare H → Absent from section (no explicit AI-attributed realized reduction in staffing needs).
- Freshworks G, Cloudflare G → Explicit (strategic-priority branch).

Two cross-filing consistency questions (H consistency; the Vertex–Coinbase G split) were retained as findings, not counted as additional observations. The calculation used the accepted reconciled table.

### Research-integrity record

Separate events, not one caveat:

1. **Coder A's exposure to Coder B's disputed classifications** occurred after original coding and before human adjudication.
2. **Coder A's retrospective prior-filing-influence disclosure** is a distinct matter, with a specific direction: Vertex influenced Freshworks G reasoning, and Pegasystems influenced Cloudflare G reasoning.
3. **Two aggregate-reporting events, neither cured:** (a) a premature cell-count tally in the entry-map planning pass, and (b) Lumen's later unauthorized aggregate disclosure in its verification report. The subsequent authorization to compute descriptive results did not retroactively cure either.

### Source identity (SEC primary-record check)

Each of the eleven filings' registrant, CIK, form type, filing date, report period, and Item 2.05 boundary was verified against SEC EDGAR primary records, and each frozen Item 2.05 section reproduced its recorded SHA-256 after the pinned normalization and extraction procedure. This is a normalized-text match, not a raw-HTML byte match, and it is Lumen's reported check, not an independent reproduction by the human research lead. Cloudflare's coded source is the 8-K/A (second Item 2.05 occurrence); Vertex's archive path uses registrant CIK 1806837 (its accession prefix 1104659 differs).

### Unresolved provenance limitations

- Historical baseline-record references are missing for certain response-hash comparisons.
- Historical completion-record baselines are missing for files 01–05 and 08 (Pegasystems, Pinterest, Atlassian, Vertex, Coinbase, and Groupon).
- A preserved response hash does not establish which source bytes Coder B received or read.
- The Freshworks sibling-subagent write warning remains unresolved; the Freshworks adjudications relied on the frozen source and the preserved coder responses, not the warning-flagged worksheet or observations.
- Zscaler's stand-alone-number inspection flag remains retained: the numbers were inspected and found embedded in prose, the flag was not cleared, and no extraction error is established by that status alone.
- The designated local workbook export has an established byte identity, but its cloud-source identity and revision number remain unauthenticated.

## Citations

1. Pegasystems — Form 8-K, filed 2026-01-12, accession 0001013857-26-000009. [Filing index](https://www.sec.gov/Archives/edgar/data/1013857/000101385726000009/index.json) · [Document](https://www.sec.gov/Archives/edgar/data/1013857/000101385726000009/pega-20260107.htm)
2. Pinterest — Form 8-K, filed 2026-01-27, accession 0001506293-26-000009. [Filing index](https://www.sec.gov/Archives/edgar/data/1506293/000150629326000009/index.json) · [Document](https://www.sec.gov/Archives/edgar/data/1506293/000150629326000009/pins-20260122.htm)
3. Atlassian — Form 8-K, filed 2026-03-11, accession 0001650372-26-000021. [Filing index](https://www.sec.gov/Archives/edgar/data/1650372/000165037226000021/index.json) · [Document](https://www.sec.gov/Archives/edgar/data/1650372/000165037226000021/team-20260311.htm)
4. Vertex — Form 8-K, filed 2026-04-28, accession 0001104659-26-050407. [Filing index](https://www.sec.gov/Archives/edgar/data/1806837/000110465926050407/index.json) · [Document](https://www.sec.gov/Archives/edgar/data/1806837/000110465926050407/tm2612960d1_8k.htm)
5. Coinbase — Form 8-K, filed 2026-05-05, accession 0001679788-26-000049. [Filing index](https://www.sec.gov/Archives/edgar/data/1679788/000167978826000049/index.json) · [Document](https://www.sec.gov/Archives/edgar/data/1679788/000167978826000049/coin-20260505.htm)
6. Freshworks — Form 8-K, filed 2026-05-05, accession 0001544522-26-000088. [Filing index](https://www.sec.gov/Archives/edgar/data/1544522/000154452226000088/index.json) · [Document](https://www.sec.gov/Archives/edgar/data/1544522/000154452226000088/frsh-20260505.htm)
7. Cloudflare — Form 8-K/A, filed 2026-05-07, accession 0001477333-26-000035 (coded source: the 8-K/A, second Item 2.05 occurrence). [Filing index](https://www.sec.gov/Archives/edgar/data/1477333/000147733326000035/index.json) · [Document](https://www.sec.gov/Archives/edgar/data/1477333/000147733326000035/cloud-20260507.htm)
8. Groupon — Form 8-K, filed 2026-05-26, accession 0001490281-26-000013. [Filing index](https://www.sec.gov/Archives/edgar/data/1490281/000149028126000013/index.json) · [Document](https://www.sec.gov/Archives/edgar/data/1490281/000149028126000013/grpn-20260521.htm)
9. SentinelOne — Form 8-K, filed 2026-05-28, accession 0001583708-26-000039. [Filing index](https://www.sec.gov/Archives/edgar/data/1583708/000158370826000039/index.json) · [Document](https://www.sec.gov/Archives/edgar/data/1583708/000158370826000039/s-20260528.htm)
10. Elastic — Form 8-K, filed 2026-06-24, accession 0001707753-26-000024. [Filing index](https://www.sec.gov/Archives/edgar/data/1707753/000170775326000024/index.json) · [Document](https://www.sec.gov/Archives/edgar/data/1707753/000170775326000024/estc-20260618.htm)
11. Zscaler — Form 8-K, filed 2026-09-03, accession 0001713683-26-000156. [Filing index](https://www.sec.gov/Archives/edgar/data/1713683/000171368326000156/index.json) · [Document](https://www.sec.gov/Archives/edgar/data/1713683/000171368326000156/zs-20260901.htm)

---

## Research and editorial disclosure

The human research lead (Dale Joseph) directed the work and made every adjudication. Two AI coders — Claude (Coder A) and Gemini (Coder B) — performed the independent coding passes. Lumen, an AI assistant, performed evidence-integrity, retrieval, and drafting-support work, and reported the SEC primary-record checks. The full methods and limitations are in the section above.

*Dale Joseph is the author of* Thought Partners: Preserving Cognitive Sovereignty in the Age of AI *and founder of the Emergence Institute. He worked for years as a consultant helping install hospital networks before turning to writing and systems thinking. He lives in Boynton Beach, Florida.*
