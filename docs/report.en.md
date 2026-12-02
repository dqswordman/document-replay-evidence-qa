# Changing the test attachment reverses the advantage of document practice

Wenzhang Du · v1.1.0 · 2026-12-01

[Download the report PDF](report.en.pdf)

Two adapters practised identical questions and answers, one with documents and one closed book. On the same 32 synthetic inventory worlds, document practice led by 19.25 percentage points with an unrelated synthetic record attached and trailed by 7.92 with length-matched WikiText. A new fit on 16 other worlds reproduced both directions. The result identifies a dependence on the test attachment. Length matching and a separate same-facts control leave the cause of the reversal open.

## A source can name a value the catalogue should leave empty

Fact-verification benchmarks such as FEVER distinguish claims that evidence supports, refutes or leaves unresolved. Here a model must also preserve what the source originally reported. A disputed value can remain the right answer to a source question while being ineligible for the verified catalogue. The three questions about one fact make that distinction measurable.

Zubiru’s inventory reports Pihene as a storage bay, and an audit rules it out. The source question still calls for Pihene. The verification question asks for its status. The catalogue question calls for an unspecified value. A fact earns one correct outcome only if all three multiple-choice responses agree with the records.

![An inventory example, evidence-status readouts, and practice with or without attached documents.](../figures/design.png)

A record reports Pihene and an audit rules it out. The right source answer still names Pihene, while the verified catalogue field must remain unspecified. Joint accuracy requires those two answers and the audit status to be correct together.

[Source](https://github.com/dqswordman/document-replay-evidence-qa/blob/v1.0.1/figures/design.pdf)

## Keeping the training answers and the test worlds fixed

Both adapters start from the same mixed-practice checkpoint and take 40 further updates on identical question–answer pairs. One reads the training documents and the other practises closed book. At test time each receives the same questions with an unrelated synthetic attachment or with length-matched WikiText. This comparison changes what the model sees during practice and what accompanies the question at test.

Each world contributes both attachment conditions and both training branches. The primary estimate pairs 32 worlds. A separate fit trains fresh adapters and tests 16 new worlds. The mixed-practice continuation matches update and supervised-answer counts, but its token count and subsequent training mix differ from either specialist.

## The reversal survives a new fit

With the synthetic attachment, the document-trained adapter’s joint accuracy exceeds closed-book practice by 19.25 percentage points (paired 95% interval +13.38 to +25.20). With WikiText it is 7.92 points lower (−12.53 to −3.55). The unit is a world, and the outcome requires all three evidence-state questions about a fact to be correct.

![Document replay leads with synthetic attachments and trails with WikiText in the original and newly trained worlds.](../figures/paired-comparison.png)

Each point is the paired difference in joint accuracy, document-trained minus closed-book, in percentage points. Intervals resample worlds. The 16-world replication trained new adapters. WikiText was length-matched to the synthetic attachment.

[Source](https://github.com/dqswordman/document-replay-evidence-qa/blob/v1.0.1/reference/paper_comparisons.csv)

On the 16 new worlds the differences are +17.16 and −6.89 points. Continued mixed practice on the original 32 worlds exceeds the stronger specialist by 5.58 points under the synthetic attachment and 9.23 under WikiText. That comparison changes several training exposures together, so it does not isolate document access alone.

Differences in joint accuracy, in percentage points, paired within world. B−A subtracts closed-book from document replay. The last row compares continued mixed practice with the better specialist separately for each attachment.

| Comparison | Worlds | Synthetic | WikiText |
| --- | --- | --- | --- |
| B − A | 32 | +19.25 | −7.92 |
| B − A | 16 | +17.16 | −6.89 |
| MIX120 − stronger specialist | 32 | +5.58 | +9.23 |

[Source](https://github.com/dqswordman/document-replay-evidence-qa/blob/v1.0.1/reference/paper_comparisons.csv)

## Scope of the attachment effect

A further control preserves the donor facts and rewrites the synthetic record as prose. With explicit verdict cues, that rewrite narrows the document-trained branch’s lead by 3.20 points. All four combinations of presentation and review cue still favor it. Presentation explains some variation under these controlled facts but leaves the reversal with WikiText unexplained.

The experiments use one Qwen3-1.7B backbone, synthetic inventory worlds and multiple-choice outputs. Length matching leaves vocabulary, discourse and familiarity free to vary. The results establish neither which of those factors drove the reversal nor how the two methods compare on open-ended real catalogues.

## Rebuild a fact’s score before averaging worlds

The release links each saved choice to the fact, question type and test attachment. The CPU replay rebuilds joint accuracy before comparing branches within each world. Source records also show the training schedule and the losses assigned to document and question practice, so the comparisons can be traced back to their defining conditions.

~~~sh
python -B verify_manifest.py
python -B reproduce.py --out replay
python -B check_methods.py
~~~

## References and materials

- [Original manuscript · PDF](https://dqswordman.github.io/assets/reports/document-replay-evidence-qa/manuscript.pdf)
- [Frozen release and checksums](https://github.com/dqswordman/document-replay-evidence-qa/releases/tag/v1.0.1)
- [Result map and reproduction scope](https://github.com/dqswordman/document-replay-evidence-qa/blob/v1.0.1/docs/reproduction.md)
- [Interactive evidence explorer](https://huggingface.co/spaces/DQSWORDMAN/document-replay-evidence-qa)
- [Method implementation and worked checks](https://github.com/dqswordman/document-replay-evidence-qa/blob/v1.0.1/docs/methods.md)
- [FEVER, evidence-based claim verification](https://aclanthology.org/N18-1074/)
