# Document replay under a change of test attachment

When Does Document Replay Help Evidence-State Question Answering?

Wenzhang Du · Open Research Reports · v1.0.3 · 2026-12-01

Two adapters practised the same inventory questions and answers. One saw the documents during practice. On 32 paired test worlds it led closed-book practice by 19.25 percentage points with an unrelated synthetic attachment, then trailed by 7.92 points with length-matched WikiText. Training new adapters on 16 fresh worlds reproduced both directions.

## One disputed inventory assignment

Zubiru’s inventory lists Pihene as its storage bay. An audit rules out that assignment. Asked what the inventory said, the model should still answer Pihene. Asked what belongs in the verified catalogue, it should leave the value unspecified. A third question asks for the verification state itself. One fact earns credit only when all three answers agree with the evidence.

![An inventory example, evidence-status readouts, and practice with or without attached documents.](../figures/design.png)

Figure 1. Follow one disputed storage assignment through the three questions. The two training branches rehearse the same answers, with the supporting documents attached in only one branch.

[Source data](https://github.com/dqswordman/document-replay-evidence-qa/blob/v1.0.1/figures/design.pdf)

## Identical practice questions, different access to documents

Both specialists start from the same mixed-practice checkpoint and take 40 additional updates on identical question–answer pairs. Branch A practises closed book. Branch B reads the documents during practice. At test time, both receive either an unrelated synthetic verification record or a WikiText passage matched in length. Joint accuracy counts facts for which all three answers are correct.

A third branch continues mixed practice. It matches the number of updates and supervised answers. Its later training mix and token count differ. The paired world is the uncertainty unit. The original specialist comparison uses 32 worlds; a fresh study trains new adapters on 16 new worlds.

## The attachment reverses the measured advantage

Joint accuracy credits a fact only when all three multiple-choice answers agree with the recorded, audited and verified states. On 32 original worlds, document minus closed-book replay was +19.25 points with unrelated synthetic attachments (95% interval +13.38 to +25.20) and −7.92 with WikiText (−12.53 to −3.55). Newly trained adapters on 16 fresh worlds gave +17.16 and −6.89 points, respectively.

![Document replay leads with synthetic attachments and trails with WikiText in the original and newly trained worlds.](../figures/paired-comparison.png)

Each point is the paired difference in joint accuracy, document-trained minus closed-book, in percentage points. Intervals resample worlds. The 16-world replication trained new adapters. WikiText was length-matched to the synthetic attachment.

[Source data](https://github.com/dqswordman/document-replay-evidence-qa/blob/v1.0.1/reference/paper_comparisons.csv)

Differences in joint accuracy, in percentage points, paired within world. B−A subtracts closed-book from document replay. The last row compares continued mixed practice with the better specialist separately for each attachment.

| Comparison | Worlds | Synthetic | WikiText |
| --- | --- | --- | --- |
| B − A | 32 | +19.25 | −7.92 |
| B − A | 16 | +17.16 | −6.89 |
| MIX120 − stronger specialist | 32 | +5.58 | +9.23 |

[Source data](https://github.com/dqswordman/document-replay-evidence-qa/blob/v1.0.1/reference/paper_comparisons.csv)

## Presentation effects with the donor facts fixed

Keep the donor facts fixed and rewrite the synthetic record as prose. With explicit verdict cues, that change reduces the document-trained branch’s lead by 3.20 points. All four combinations of presentation and review cue still favor that branch. Reformatting these facts explains part of the change in its lead, while the reversal under WikiText remains unexplained.

The experiments use one Qwen3-1.7B backbone, synthetic worlds and multiple-choice outputs. Length matching leaves differences in vocabulary, discourse and familiarity. Real catalogues also require open-ended answers, source credibility and a cost model for incorrect entries. Those decisions lie beyond these readouts.

## Rebuild joint accuracy from the saved choices

The release includes individual choices, world-level scores, fixed question plans and source attribution. On CPU, the replay checks 435,456 choices from the three follow-up studies, verifies 472 paired effects and writes 17 comparisons. The result map identifies the archived evidence for the earlier synthetic analyses and the original WikiText comparison.

The released context schedule verifies 1,440 mixed slots per world across 32 worlds. Recombining the document and question losses also recovers all 7,680 logged training-step objectives in the mixed and new-world studies. The adapter and Adam routines are included.

```sh
python -B verify_manifest.py
python -B reproduce.py --out replay
python -B check_methods.py
```

## Citation and materials

[Original manuscript · PDF](https://dqswordman.github.io/assets/reports/document-replay-evidence-qa/manuscript.pdf) · [Frozen release and checksums](https://github.com/dqswordman/document-replay-evidence-qa/releases/tag/v1.0.1) · [Result map and reproduction scope](https://github.com/dqswordman/document-replay-evidence-qa/blob/v1.0.1/docs/reproduction.md) · [Interactive evidence explorer](https://huggingface.co/spaces/DQSWORDMAN/document-replay-evidence-qa) · [Method implementation and worked checks](https://github.com/dqswordman/document-replay-evidence-qa/blob/v1.0.1/docs/methods.md)
