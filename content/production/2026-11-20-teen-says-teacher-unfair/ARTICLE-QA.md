# Article QA — Your Teen Says a Teacher Is Unfair

**State:** ARTICLE_ONLY_LIVE_VERIFIED. Independent initial QA: FIX, provisional v4 §15 18/20. Focused independent recheck: PASS after repairs. H15 remains no-data but Eric waived that planning gate on 2026-11-25. Eric approved article publication on 2026-12-03; Pinterest and email remain held.

## Preserved first findings and closure

1. `ARTICLE.md` initially grouped child protection with health/safety under an adjacent GOV.UK child-abuse source. Repaired with separate child-protection and unsafe/self-harm paragraphs, each with its matching adjacent authority; NIMH supplies immediate-help and life-threatening guidance. The focused reviewer directly checked the NIMH and GOV.UK pages: **closed**.
2. `PUBLISH.json` SEO title plus site suffix was 71 characters, above the 60-character gate. Shortened to “Unfair Mark? Help Your Teen Ask | Old Wisdom Retold” (51); description 154: **closed**.
3. The process/safety passage was dense, and concept records still said no article existed. Split the jurisdiction/process guidance into shorter paragraphs and reconciled STRATEGY.md, CONTENT-CARD.md and EVIDENCE-MAP.md while retaining the original FIX history. Focused reviewer judged the bold-labeled safety section scannable: **closed**.

## Independent recheck

**Verdict: PASS for internal review.** The reviewer confirmed the criterion → actual decision → precise ask mechanism, four ordinary/access/process-distress/urgent lanes, no grade or legal outcome promise, optional War Playbook chapter bridge after a standalone parent answer, source/claim parity, and jurisdiction-bounded numbers. Busy-parent opening, three-part check and scripts passed; measured reading grade 7.4 and average sentence length 11.9 words. In-memory renderer showed no Markdown/comment leakage. Exact-bundle `python scripts/site.py check content/production/2026-11-20-teen-says-teacher-unfair` passed. GM independently reran that check, in-memory render, metadata lengths, and `python -m unittest discover -s tests` (9/9). No release-stage rendered page or live URL has been validated.

**Score:** The first independent reviewer assigned provisional v4 §15 **18/20**, then returned FIX due to the three defects above. The focused reviewer closed those defects and returned PASS; no higher numerical score was assigned. Record 18/20 as the accepted assessed score, not the former schema-floor placeholder 16. No hard-fail condition remains in the reviewed draft; score alone is not a release decision.

**Internal review approval (2026-11-24):** Eric replied “approve” to the internal-review request. The request explicitly excluded publication approval. Recorded in `RELEASE.json` as editorial review only; article, Pinterest and email remain held.

**Article-only release staging (2026-12-03 NZDT):** Eric replied “approve” to the explicit article-publication request. GPT Image 2 full-generation hero and its 1536×1024, 800×533, 480×320 and 1200×630 WebP derivatives were visually checked for a teen comparing marked work and a rubric with her father, realistic hands, intact crop and no legible text. Scoped validation, site build, generated-output check, nine unit tests and local SEO 20/20 passed. Independent staged-diff QA, Cloudflare Pages deployment for `d812fba` and canonical live smoke passed; production SEO gate 20/20, hero and discovery surfaces verified on 2026-12-03. Pinterest and email remain held.
