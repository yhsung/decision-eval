# 001 — 決策模型評測 Survey：AA Decision Index 可信度與公開資料集清單

> **狀態**：狀態 1（調研與決策參考；有 report、無 plan）
> **建立日期**：2026-11-29
> **範圍**：Artificial Analysis Decision Index v2.1 的方法論可信度分析，以及網路上可直接取得的決策模型（System One）公開評測資料集清單。

---

## 摘要

Artificial Analysis（AA）Decision Index v2.1 是**方法論透明度異常高、但獨立性與統計嚴謹度中等**的評測。可信的是「同版本內的相對排序趨勢」；不可信的是「絕對分數、1 分之內的名次、跨版本比較、45% 私有題的可重現性」。它適合作為選型起點，不適合作為驗收依據。

公開資料集方面，本次 survey 區分為「已可取得題目與標籤」與「僅論文／發布狀態未確認」兩組；首選僅放前者。TypedBench 與 OmniDecisionBench 目前均不可直接使用。

---

## 1. AA Decision Index v2.1 量什麼

| 項目 | 內容 |
|---|---|
| 核心指標 | Decision Score = `50 × (1 + Accuracy − Brier)`，對所有決策 threshold 平均 payoff |
| 六個子測評 | AA-Paperclip 30%、EvalSafe-O\*NET-AA 15%、When2Call 10%、AA-Omniscience-Decision 15%、HLE-MultiChoice 15%、AA-Symmetry 15% |
| 與常見榜單差異 | 不只看「選對沒有」，還看「講的機率是否可信」（校準）；拒答有對應處理 |
| 版本 | v1.0（2026-10-13）→ v2（11-08）→ v2.1（11-12 前後）；**分數不可跨版比較** |

這個設計有統計基礎：Brier 是 proper scoring rule，對所有 threshold 平均可避免「選一個 cutoff」的任意性。

---

## 2. 可信度分析

### 2.1 可信的證據

- **方法論公開度高**：公式、declining 怎麼計、missing answer 怎麼補、When2Call 被剔除的 229 個 task ID 全部列出；語言模型強制輸出機率後會 rescale 到和為 1、格式不符就重問一次，都有記載。
- **成本分析比別人誠實**：指出 GLiDE 每個問題都重新計一次文件 input，造成成本約 Drex Max 的 8 倍，盡管 list price 只高約 33%。這是 API 計費形狀，不是模型能力——AA 有揭露。
- **動機與獨立研究一致**：Arize 獨立評測（8 模型、3 類任務、95% CI）發現 wording 反轉會讓 Liquid d1 從 ROC AUC 0.92 掉到 0.17、Jeeves 從 0.85 掉到 0.25，支持「一致性」值得量。
- **被主流引用**：Microsoft、Meta、OpenAI、Anthropic、Fed、WSJ 等列為引用方（AA 自述）。

### 2.2 不可信或需打折的地方

**利益衝突與循環論證（結構性）**

- EvalSafe-O\*NET-AA 由 **TypeSafe** 建置，佔 15%；TypeSafe 同時銷售榜上的 Jev（v1 第一名，v2 67.0）。AA 有揭露，但這是供應商參與制定自己的考卷。
- EvalSafe **沒有 ground truth**：標準答案是 GPT-6 Astra 與 Claude Fable 5.1 的概率共識，且只保留兩者一致的 6,582/7,500 題，排除 918 題分歧／平手／無答。等於用兩個前沿模型定義「正確」，再讓其他模型去考，並系統性移除困難題。
- Nathan Lambert 指出 AA 的商業模式是**向 labs 收費驗證結果**——客戶即受測者。他的評價是：信任 AA 的「準確性」，但不是最信任其「公平性」。

**45% 私有資料 → 不可重現**

- AA-Paperclip（30%）與 AA-Omniscience-Decision（15%）完全私有；AA-Symmetry 的改寫也建立在私有題上。
- 外部無法檢查標註錯誤、資料污染或題目偏向。私有化降低 benchmaxxing，但也拿掉「社群找 bug、逼榜單進步」的機制。

**統計不確定性未並列呈現**

- v2 文章說前三名在 1 分內（73.4 / 72.8 / 72.4），但方法論與文章都沒有 bootstrap 區間。對比 Arize 用 95% CI、CI 重疊即判平手；德州州立大學論文用 cluster bootstrap + Holm correction。1 分之差很可能只是噪聲。

**指標設計的隱含假設**

- `AA-Paperclip` 把整份文件的信心設為 15 個答案概率的**乘積**，假設答案獨立；同份文件的事實高度相關，官方也承認小校準誤差會複利。
- `AA-Symmetry` 獎勵「跨改寫不變」；AA 自己指出 Baseten 模型領先是靠高拒答率——一直說「不知道」在任何改寫下都一致。
- Declining 的概率不計入 p，但答案仍是最高概率的非拒答選項；「高機率說不知道 + 勉強選一個」得到較溫和懲罰。
- 同一個 GPT-6 Luna：Decisions API 61.7（17 個決策模型中第 13）vs 普通 LLM max 76.4（總榜第 2）。差距可能來自 packaging／概率上報方式，而非模型本身。

**獨立研究顯示榜單沒測到的事可能更關鍵**

- 德州州立大學 arXiv 2610.00346v2：harness、frozen inputs、SHA-256、分析碼全公開。結論是**有標註資料時，fine-tuned DeBERTa-v3-large 在幾乎所有 labeled benchmark 上最高**；在 5% risk 保證下 Jev 只剩 0.528 coverage；yes/no 互換會讓 Jev 每 100 題翻轉 50.5 題。Decision Index 沒有 trained classifier baseline，也沒有 held-out selective risk。

### 2.3 版本震盪（含 v2.1 具體變更）

方法論 Version History（415–424 行）明列 v2.1 **只改一項**：AA-Symmetry 升級到 v1.1。

| 變體 | v1.0 | v2.1 |
|---|---|---|
| Order variation（40 題） | 選項順序／標籤互換 | 選項描述移入 input `state`，問題只給標籤；順序仍變 |
| Options reworded（40 題） | 移動標籤 | 小幅措辭改寫，意義不變 |
| Question negated（40 題） | 不變 | 不變 |

技術理由（397 行）：v1.0 的 80 個順序／標籤互換變體，在 API 按文字排序選項時會退化成**完全相同的輸入**，為維護 benchmark integrity 而替換。

這對可信度是雙向的：

- **加分**：AA 發現缺陷就修，並在方法論留下具體原因。
- **強化不可比**：連 Symmetry 的變體定義都換了，v2 與 v2.1 的 Symmetry 分數與總分不但因量表不同不可比，連「一致性」的定義都不同。
- **關鍵取捨**：外部研究顯示 label-swapping／wording flip 正是決策模型最脆弱之處。AA v2.1 為了 integrity 拿掉標籤互換，改測小幅措辭改寫——這讓 v2.1 的 Symmetry 更像表面魯棒性，**反而不再覆蓋外部證據指出的最嚴重失效模式**。

### 2.4 使用建議

| 情境 | 做法 |
|---|---|
| 讀名次 | 只看同版本 ±3 分群組，不要解讀 1 分差距 |
| 選型 | 取榜首 2–3 個，用自己的 private eval 驗收 |
| 上線前 | 必跑 wording flip 測試（AA v2.1 已不測標籤互換） |
| 固定 threshold 的場合 | 不要用 Decision Score，改用你自己 threshold 的 payoff |
| 成本比較 | 先確認 API 是「每文件計一次」還是「每問題計一次」 |
| 跨版本 | 禁止把 v1/v2/v2.1 分數放在同一張圖 |

---

## 3. 公開評測資料集

分組依據：**A 組已可取得題目與標籤**；**B 組只有論文或發布狀態未確認**。首選僅放 A 組。

### 3.1 A 組：已可取得題目與標籤（首選）

#### 專為決策模型設計

| 資料集 | 規模 | 取得方式 | 適合補什麼 |
|---|---|---|---|
| **System One Bench** | 3,250 text cases／4,850 decisions + 1,200 image；16+6 datasets；EN/FR/AR | GitHub repo 含 frozen `data.lock.json` 與 build scripts；code Apache-2.0、results CC BY 4.0 | 95% CI、異常高分旗標、多語、視覺 |
| **typed-decisions** | 400 test cases／2,000 decisions；4 workflows；train 各 300 | HF dataset parquet，`load_dataset` 直接取；public predictions 可 rescore | 自己跑、KL／Brier／ECE 重算 |
| **S1MB** | 137 benchmarks、14,009 cases、26,269 judgments、106 subsets；23 模型；快照 2026-09-30 | HF dataset + code + results + leaderboard 全公開 | 廣度、泛化；caveat 見表下註記 |
| **DecisionBench** | 43 tasks、23,900 rows、28 domains；22,700 applied + 1,200 reasoning | HF dataset pinned revision；row-level evidence + results repo | task-level 診斷、推理 track |
| **system-one-model-benchmark** | 160 cases、31 templates、10 controls、11 ambiguity | GitHub committed `cases.jsonl` + SHA-256；Apache-2.0 | ambiguity、high-confidence errors |
> **S1MB caveat**：作者自述其自身模型 bekko-system-one-v0 的訓練 manifest 與 S1MB 評測 manifest 有 77 個 subset 名稱重疊。這是作者對自己模型訓練背景的揭露，不是 S1MB benchmark 本身的 train/eval 污染。

#### 通用公開資料集

| 資料集 | 取得方式 | 用途 |
|---|---|---|
| EvalSafe-O\*NET-AA | HF parquet（含 67,500 run_results） | AA 用的 15%；共識標註可自行比對 |
| When2Call | HF dataset（3,652 MCQ + 300 judge + train sets） | tool calling |
| WildGuardMix | HF `allenai/wildguardmix` | safety classification |
| RAGTruth | HF `flowaicom/RAGTruth_test` | hallucination detection |
| HLE | HF `cais/hle` | reasoning |
| CLINC-150／Banking77 | HF `contemmcm/clinc150`、`PolyAI/banking77` | 分類；但已被 pretraining 廣泛污染 |

### 3.2 B 組：僅論文／發布狀態未確認（不列首選）

| 資料集 | 狀態 |
|---|---|
| **TypedBench**（arXiv 2610.11392） | 方法完整（9 suites、null ECE、cost matrix、2–255 選項），但 GitHub repo search 0 筆、HF dataset search 0 筆，**找不到實際資料或 generator 連結**。找到 release 後可升為首選。 |
| **OmniDecisionBench**（arXiv 2611.28924） | 論文寫 "code and dataset will be available"；官方 repo `api.github.com/repos/Glax147/OmniDecisionBench/contents/` 回 **HTTP 404**。 |
| **PWS-Decisions** | HF 頁面回 401，需授權；不算直接可取。 |

### 3.3 依需求挑選（只從 A 組）

- **想要 95% 區間與污染旗標** → System One Bench
- **想自己跑、自己重算** → typed-decisions（HF Jobs 一條指令）
- **要比廣度與泛化** → S1MB
- **要逐 task 診斷** → DecisionBench
- **要 wording flip** → A 組沒有現成資料；用 When2Call／WildGuardMix 搭配 Arize 的正反問法自建
- **要多模態** → System One Bench 的 vision track（OmniDecisionBench 先排除）

---

## 4. 落差

- 沒有取得 AA 的 per-question raw data，無法自行重算 Brier 或置信區間；「AA 沒報告 CI」是**在方法論頁面沒找到**，不是絕對斷言。
- 沒找到針對 Decision Index 的完整第三方逐題重現；找到的是相鄰、受控的獨立研究（Arize、arXiv）。
- TypedBench 與 OmniDecisionBench 已確認目前不可直接使用；PWS-Decisions 需 HF 授權，未驗證其內容。
- A 組中部分 gold 是模型生成：typed-decisions 用 teacher 三次取樣平均、EvalSafe 用 Astra／Fable 共識。「跟 teacher 一致」不等於「正確」。
- 沒有實際下載或執行任何資料集；分組依據是 API 回應、模型卡與論文。

---

## 5. 佐證

### AA Decision Index

- [Decision Index 方法論](https://artificialanalysis.ai/methodology/decision-index)（Version History 415–424 行、AA-Symmetry v1.1 397 行）
- [Decision Index v2 發布說明](https://artificialanalysis.ai/articles/decision-index-v2)
- [Decision Index v1 發布說明](https://artificialanalysis.ai/articles/artificial-analysis-decision-index)
- [Decision Index v2.1 排行榜](https://artificialanalysis.ai/evaluations/artificial-analysis-decision-index)
- [Interconnects — Artificial Analysis v5 and the benchmarker's dilemma](https://www.interconnects.ai/p/artificial-analysis-v5-and-the-benchmarkers)
- [TypeSafe — Lies, Damned Lies, and Benchmarks](https://typesafe.ai/blog/antibenchmaxxing)
- [Arize — Decision model benchmark](https://arize.com/blog/decision-model-benchmark/)
- [arXiv 2610.00346 — Benchmarking System One decision models](https://arxiv.org/html/2610.00346v2)
- [LLM Match Maker — AA Decision Index v2 分析](https://www.llmmatchmaker.com/blog/aa-decision-index-v2)

### 公開資料集

- [System One Bench](https://github.com/alilibx/system-one-bench)
- [typed-decisions](https://huggingface.co/datasets/LocalLLaMA/typed-decisions)
- [S1MB dataset](https://huggingface.co/datasets/hotchpotch/s1mb-dataset) · [S1MB 說明](https://huggingface.co/blog/hotchpotch/system-one-mosaic-benchmark)
- [DecisionBench dataset](https://huggingface.co/datasets/Hanno-Labs/decision-bench) · [DecisionBench 說明](https://huggingface.co/blog/Hanno-Labs/decisionbench-bosun-v3-1)
- [system-one-model-benchmark](https://github.com/kaushr/system-one-model-benchmark)
- [EvalSafe-O\*NET-AA](https://huggingface.co/datasets/typesafeAI/evalsafe-onet)
- [When2Call](https://huggingface.co/datasets/nvidia/When2Call)
- [WildGuardMix](https://huggingface.co/datasets/allenai/wildguardmix)
- [RAGTruth](https://huggingface.co/datasets/flowaicom/RAGTruth_test)
- [HLE](https://huggingface.co/datasets/cais/hle)
- [TypedBench 論文](https://arxiv.org/html/2610.11392)（B 組）
- [OmniDecisionBench 論文](https://arxiv.org/abs/2611.28924)（B 組；repo 404）
