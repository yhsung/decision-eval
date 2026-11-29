# decision-eval

決策模型（System One / decision models）評測相關的調研與資料集清單。

## 報告

- [001 — 決策模型評測 Survey：AA Decision Index 可信度與公開資料集清單](reports/001-decision-eval-survey.md)

## 目前結論（濃縮版）

Artificial Analysis Decision Index v2.1 方法論透明度高，但 45% 私有題不可重現、EvalSafe 由 TypeSafe 建置且用模型共識當 ground truth、1 分之內名次無置信區間。適合作選型起點，不適合作驗收依據。

公開資料集分成兩組：

- **A 組（已可取得題目與標籤，首選）**：System One Bench、typed-decisions、S1MB、DecisionBench、system-one-model-benchmark，以及 EvalSafe-O\*NET-AA、When2Call、WildGuardMix、RAGTruth、HLE、CLINC-150／Banking77。
- **B 組（僅論文／未釋出）**：TypedBench（找不到 repo/dataset）、OmniDecisionBench（repo 404）、PWS-Decisions（HF 401）。

詳見 [完整報告](reports/001-decision-eval-survey.md)。
