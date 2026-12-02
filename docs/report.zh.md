# 只换测试附件，带文档练习的优势便会反转

Wenzhang Du · v1.1.0 · 2026-12-01

[下载报告 PDF](report.zh.pdf)

两种适配器练习完全相同的问答，一种能看文档，另一种闭卷。在同样 32 个合成库存世界上，测试时附上一份无关的合成记录，带文档练习领先 19.25 个百分点。换成长度匹配的 WikiText，又落后 7.92 个百分点。重新训练后在另外 16 个世界上测试，两个方向都复现了。结果定位了测试附件的影响，长度匹配与另做的同事实对照仍不足以确定反转的原因。

## 来源写出了库位，核验目录却应留空

FEVER 等事实核验任务区分证据支持、反驳或未能判定的主张。这个任务还要求模型记得来源原本写了什么。一个有争议的值可以是来源问题的正确答案，同时不能录入核验目录。同一事实上的三道题把这种区别变成可计分的要求。

Zubiru 的库存记录把库位写作 Pihene，审计随后排除了这个分配。问来源写了什么，仍应回答 Pihene。问核验状态，要报告审计结论。问目录能填什么，则应留下未指定值。三项选择都与记录一致，这个事实才算答对。

![库存实例、证据状态读出和带文档或闭卷的复习方案。](../figures/design.png)

原记录写着 Pihene，审计排除了这个库位。回答来源时仍应写 Pihene，核验目录则要留空。这两项与审计状态三者同时答对，联合准确率才计一分。

[来源](https://github.com/dqswordman/document-replay-evidence-qa/blob/v1.0.1/figures/design.pdf)

## 固定练习答案与测试世界

两种适配器从同一个混合练习检查点出发，用相同问答继续更新 40 次。一种练习时阅读文档，另一种闭卷。测试时给两者同一批题，分别附无关合成记录或长度匹配的 WikiText。由此可以交叉比较练习时能看到什么，以及测试题带着怎样的附件。

每个世界都经历两种附件和两种训练分支。主比较按 32 个世界配对。独立复验重新训练适配器，并在 16 个新世界上测试。继续混合练习的分支与两种专门训练拥有相同更新次数和监督答案数，后续训练搭配与词元数则不同。

## 独立重训后，反转仍出现

附合成记录时，带文档练习的联合准确率比闭卷练习高 19.25 个百分点（配对 95% 区间 +13.38 至 +25.20）。换成 WikiText 后低 7.92 个百分点（−12.53 至 −3.55）。估计单位是世界，计分要求同一事实的三个证据状态问题全部答对。

![原始与新训练的世界中，合成附件下文档回放领先，WikiText 附件下则落后。](../figures/paired-comparison.png)

点为文档回放减闭卷回放的联合准确率配对差，单位为百分点。区间以世界为抽样单位。16 个世界的复核重新训练了适配器。WikiText 附件与合成附件匹配长度。

[来源](https://github.com/dqswordman/document-replay-evidence-qa/blob/v1.0.1/reference/paper_comparisons.csv)

在 16 个新世界上，两项差值分别为 +17.16 和 −6.89 个百分点。原来 32 个世界上的混合练习分支，在合成附件下比表现更好的专门分支高 5.58 个百分点，在 WikiText 下高 9.23。混合分支同时改变了多项训练暴露，这一比较不能单独归因于能否看文档。

在同一世界内配对的联合正确率差值，单位为百分点。B−A 是带文档复习减闭卷复习。末行分别在每类附件上，用混合续训与该条件下较好的专门化分支比较。

| 比较 | 世界数 | 合成附件 | WikiText 附件 |
| --- | --- | --- | --- |
| B − A | 32 | +19.25 | −7.92 |
| B − A | 16 | +17.16 | −6.89 |
| MIX120 − stronger specialist | 32 | +5.58 | +9.23 |

[来源](https://github.com/dqswordman/document-replay-evidence-qa/blob/v1.0.1/reference/paper_comparisons.csv)

## 附件效应能解释到哪里

另一项对照把捐赠记录改写为散文，事实内容保持不变。保留明确判定提示时，这次改写使带文档分支的领先幅度缩小 3.20 个百分点。呈现方式和提示的四种组合仍都由带文档分支领先。呈现方式解释了固定事实条件下的部分差异，尚未解释 WikiText 引起的反转。

实验使用一个 Qwen3-1.7B 基座、合成库存世界和多项选择输出。长度匹配以后，词汇、篇章结构和熟悉度仍可同时变化。哪一项造成反转，以及真实目录的开放式问答会怎样，都要用新的对照回答。

## 先还原单个事实的得分，再在世界间比较

公开记录将每次选择连到事实、题型和测试附件。CPU 回放先重建每个事实的联合准确率，再在同一世界内比较分支。训练安排及分配到文档练习和问答练习的损失也有对应记录，便于核查实际比较条件。

~~~sh
python -B verify_manifest.py
python -B reproduce.py --out replay
python -B check_methods.py
~~~

## 引用与材料

- [原版论文 · PDF](https://dqswordman.github.io/assets/reports/document-replay-evidence-qa/manuscript.pdf)
- [固定版本与校验值](https://github.com/dqswordman/document-replay-evidence-qa/releases/tag/v1.0.1)
- [结果映射与复现范围](https://github.com/dqswordman/document-replay-evidence-qa/blob/v1.0.1/docs/reproduction.md)
- [交互式证据浏览](https://huggingface.co/spaces/DQSWORDMAN/document-replay-evidence-qa)
- [方法源码与核验说明](https://github.com/dqswordman/document-replay-evidence-qa/blob/v1.0.1/docs/methods.md)
- [FEVER，基于证据的主张核验](https://aclanthology.org/N18-1074/)
