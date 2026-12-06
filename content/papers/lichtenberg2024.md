---
id: "lichtenberg2024"
title: "Large Language Models as Recommender Systems: A Study of Popularity Bias"
zhTitle: "把 LLM 當推薦系統：熱門偏誤研究"
citation: "Lichtenberg et al. (2024)"
authors: ["Lichtenberg", "Buchholz", "Schwöbel"]
year: 2024
venue: "arXiv preprint arXiv:2406.01285 (v1, 3 June 2024)"
doi: "10.48550/arXiv.2406.01285"
theme: "bias"
status: "已精讀"
tags: ["PopularityBias", "RecommenderSystems", "LLMRecommender", "BiasMetric", "MovieLens"]
related: ["flederhosanagar2009", "kamruzzaman2024", "zatuchin2026"]
summary: "作者提出新指標「對數熱門度差」，比較 LLM 與傳統演算法推薦電影：LLM 的熱門偏誤多半較低（Claude 2.1 為 0.377，UserKNN 為 0.630），但命中率低很多（HR@10：0.054 對 0.411）。"
---

## 研究問題

> [!success] 重點
> 先建立一個說得清楚的熱門偏誤指標，再比較 LLM 推薦器和傳統推薦器誰比較偏，以及用提示能不能減偏。

### 研究目的（Introduction, p. 1）
1. 列出熱門偏誤指標應具備的條件，檢查既有指標，並提出符合條件的新指標。
2. 建立一個可接在任何通用 LLM 上的簡單推薦器，和傳統基準比較。
3. 用提示減偏，觀察準確度與熱門偏誤之間的取捨。

### 研究問題（Section 4, p. 5）
- **RQ1**：現成 LLM 做成的推薦器，和傳統行為資料推薦器相比，準確度與熱門偏誤如何？
- **RQ2**：簡單的提示減偏策略有多有效？準確度要付出多少代價？

## 研究方法

### 新指標：對數熱門度差（log popularity difference）（Section 3, pp. 3–5）
- **五個條件**：統計上穩定（資料越多越精確）、以 0 為中心、反對稱（正負偏誤同等看待）、對長尾敏感（冷門品項的變化影響較大）、單調。
- **檢查既有指標**：平均熱門度提升、Gini 指數、熱門度排名相關、Herfindahl 指數，各自有不符合的條件（Table 1, p. 5）。
- **新指標**：推薦清單中各品項 log 熱門度的平均，減去使用者看過品項 log 熱門度的平均。正值代表推得比使用者習慣的更熱門，負值代表更冷門（Section 3.3, p. 5）。
- 熱門度 φ 以電影在資料集中的總評分數近似（Section 4.3, p. 6）。

### 資料（Section 4, p. 5；Figure 1, p. 6）
- MovieLens 10M：72,000 位使用者對 10,000 部電影的 1,000 萬筆評分。
- 熱門度分布的最佳擬合是 Pareto 分布，估計 α = 0.68，平均數與變異數都不存在。

### LLM 推薦器：WOK（World Knowledge recommender）（Section 4.1, pp. 5–6；Appendix A.1, p. 11）
- 只靠模型預訓練得到的知識，沒有用 MovieLens 訓練；提示給出使用者的觀看紀錄，要求推薦 10 部電影。
- 限制：不可推 2008 年以後的電影（資料集沒有）、不可推已看過的電影。
- 模型：gpt-3.5-turbo-0613、gpt-4-1106-preview、claude-instant-1.2、claude-2.1；temperature 0.0。

### 基準與評估（Section 4.2–4.3, p. 6）
- ItemKNN、UserKNN（K = 30）、TopPop（永遠推最熱門的）、Random。
- 每位使用者的評分切成訓練與測試；5 折，每折抽 1,000 位使用者，報告平均 ± 標準誤。

### 減偏提示（Section 4.5, p. 7）
- **mitigate**：要求推薦和使用者過去觀看熱門程度相當的電影。
- **minimize**：要求推薦獨立、小眾、較不知名的電影，避開主流大片。

## 主要發現

> [!success] 重點
> 不用任何減偏手段，LLM 推薦器的熱門偏誤就比多數傳統演算法低；但準確度遠不如協同過濾。用提示可以把偏誤壓到負值，代價是準確度大幅下降。

### LLM 推薦器的熱門偏誤多半比傳統演算法低
- 熱門偏誤最低的是 Claude 2.1 版 WOK（0.377）；四個 LLM 中只有 GPT-3.5 版（0.682）高於偏誤最低的傳統基準 UserKNN（0.630）（Table 2, p. 7；Section 4.4, p. 6）。

| 推薦器 | HR@10 | 熱門偏誤 |
| :--- | :--- | :--- |
| Random | 0.001 | −4.020 |
| TopPop | 0.014 | 1.455 |
| ItemKNN | 0.282 | 0.957 |
| UserKNN | **0.411** | 0.630 |
| WOK-claude-v1 | 0.057 | 0.565 |
| WOK-claude-v2.1 | 0.054 | **0.377** |
| WOK-gpt-3.5 | 0.067 | 0.682 |
| WOK-gpt-4 | 0.081 | 0.392 |

（出處：Table 2, p. 7）

- Random 有很強的負偏誤，表示 MovieLens 使用者看過的電影本來就比平均熱門很多（Section 4.4, p. 6）。

### LLM 推薦器很少給出無效推薦，但準確度低
- 所有 LLM 推薦器每 10 部至少有 8.5 部是有效推薦（Section 4.4, p. 6）。
- 準確度最好的是 UserKNN；作者認為差距可能是因為 LLM 只看得到單一使用者的紀錄，協同過濾則看得到所有人的互動（Section 4.4, pp. 6–7）。

### 溫和的減偏提示效果有限，強力提示會犧牲準確度
- **mitigate**：所有模型的偏誤都略降，但除了 Claude 2.1（0.377 → 0.181），其他都和原值相近；除了 claude-v1，偏誤下降都伴隨準確度下降（Table 3, p. 8；Section 4.5, p. 7）。
- **minimize**：四個模型都變成負偏誤（例如 GPT-4 從 0.392 變成 −0.972），但 HR@10 從 0.081 掉到 0.005（Table 3, p. 8）。
- 無效推薦在減偏後明顯增加（Claude 2.1 除外），例如 GPT-3.5 minimize 每 10 部有 3.393 部無效（Table 3, p. 8）。作者提醒，模型推的冷門電影可能只是不在資料集中，卻被算成無效（Section 4.5, p. 7）。

### 指標之間的關係
- 對數熱門度差與平均熱門度提升高度相關（Kendall's τ = 0.97），與 Gini（−0.78）、Herfindahl（−0.53）呈負相關，因為後兩者衡量的是熱門度的「分散程度」而非「平均高低」（Figure 4, p. 8；Section 4.6, pp. 7–8）。
- 平均熱門度提升在加入最熱門的單一品項時會突然跳動，對個別熱門品項過度敏感（Appendix B, p. 11）。

## 限制與未來方向

### 研究限制
- **刻意簡化的推薦器**：WOK 沒有微調、沒有 RAG，準確度不是最先進的（Section 5, p. 8）。
- **只有電影一個領域**：作者選電影是因為網路上電影資料多，LLM 應該表現不錯（Section 4, p. 5；註 1, p. 2）。
- **無效推薦的計算**：LLM 不知道資料集只有 10,000 部電影，推冷門電影可能被誤判為無效（Section 4.5, p. 7）。
- **沒有動態**：熱門偏誤研究關心的是長期「富者越富」，本研究沒有建模或測量時間動態（Section 5, p. 9）。
- **指標不一定適用所有研究**：作者承認新指標未必適合所有應用情境（Conclusion, p. 9）。

### 未來研究方向（Section 5, pp. 8–9）
1. 用微調、RAG 接上電影目錄、思維鏈提示等方法提高準確度。
2. 用自動提示最佳化找出介於 mitigate 與 minimize 之間的減偏方式。
3. 評估以意圖為基礎（intent-based）的 LLM 推薦表現。

> [!warning] 論文未提及
> 論文沒有測試商品或品牌推薦，也沒有測試會上網搜尋的 AI 助理；結果是否適用電商情境沒有討論。
