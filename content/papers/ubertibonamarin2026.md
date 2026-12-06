---
id: "ubertibonamarin2026"
title: "\"If I Had to Buy Just ONE: Galaxy S26 Ultra\": Auditing AI-Generated Product Recommendations"
zhTitle: "「如果只能買一支：Galaxy S26 Ultra」：稽核 AI 生成的商品推薦"
citation: "Marin et al. (2026)"
authors: ["Marin", "Bertaglia", "Astante", "Rijsbosch", "Dijck", "Hannák", "Spanakis", "Kollnig"]
year: 2026
venue: "arXiv preprint (cs.CY)"
doi: "10.48550/arXiv.2609.18729"
theme: "bias"
status: "已精讀"
tags: ["AlgorithmicAudit", "ProductRecommendations", "GenerativeSearch", "SourceCitation", "DigitalServicesAct", "ChatGPT"]
related: ["wu2026", "arshad2026", "aggarwal2024", "allouah2026"]
summary: "作者用 117 個真實購物問題重複詢問五種 AI 系統，發現 ChatGPT 有 79% 的回答以第一人稱推薦商品（Gemini 7%）；同一問題 ChatGPT 與 Gemini 平均只共用 5.4% 的來源網域，API 與網頁介面也只共用 12–15%。"
---

## 研究問題

> [!success] 重點
> 不同 AI 系統給的商品推薦和來源差多少？外部稽核者能不能用 API 代替消費者實際看到的介面？

### 研究問題（Introduction, p. 2）
- **RQ1**：熱門 AI 聊天機器人的商品推薦有何差異，重複詢問時又如何變化？
- **RQ2**：AI 聊天機器人推薦商品時引用哪些來源，不同業者之間有何差異？
- **RQ3**：外部稽核者（研究者、NGO、監管機關）能在多大程度上依賴平台 API 來稽核消費者使用的聊天機器人？

### 研究目的
1. 補上兩個缺口：既有研究多看一般問題而非購物問題；稽核多用 API 與研究者自編的模板問題（p. 2）。
2. 建立以真實使用者問題為基礎的購物問題資料集 ConsumerQ（p. 3）。

## 研究方法

### ConsumerQ 資料集（pp. 3）
- 從 LMSYS-Chat-1M 與 WildChat-1M 這兩個真實 LLM 對話資料集中篩選。
- 先用 gpt-5.4-nano 標出 3,432 則可能是購物諮詢的問題，再由三位標註者人工確認；共同標註 852 則的一致性 α = 0.65。
- 最後確認 **2,528 則**購物諮詢問題，篩選精確率 89.0%。

### 實體商品問題子集（p. 3）
- 排除太具體或含地理資訊的問題後，人工驗證得到 **117 則**問題；中位數長度 8 個字，原文照送、保留原本的拼字。

### 稽核條件（pp. 3–4）
- 五種條件：ChatGPT 介面、ChatGPT API、Gemini 介面、Gemini API、Google AI Overviews。
- 每則問題在每種條件各問 3 次：117 × 3 × 5 = **1,755 次觀察**，其中 1,536 次有回答。
- 每輪重新洗牌問題順序；同一問題的重複間隔中位數約 1.8–2.5 小時。
- 每次介面請求後立刻送出相同的 API 請求，702 組配對的延遲中位數 0.17 秒。

### 收集環境（p. 4）
- 介面用 Patchright（Playwright 的修改版）自動化，每次用全新瀏覽器設定、未登入、拒絕非必要 cookie、不保留對話紀錄。
- 透過荷蘭的住宅 IP 輪換代理送出；語系 en-NL、時區 Europe/Amsterdam。
- API 使用 gpt-5.6-luna 與 gemini-3.5-flash-lite，並開啟網路搜尋或 Google 搜尋接地。
- AI Overviews 於 2026 年 9 月 4–5 日收集 351 次搜尋，其中只有 134 次（38.2%）有可解析的 AI Overview 內容。

### 標註（pp. 2, 4）
- 以 LLM 標註，但先建立編碼手冊、由人工建立黃金標準，評估 LLM 的一致性後才用於其餘資料。

## 主要發現

> [!success] 重點
> AI 給的購物建議不是一個固定答案：推薦的商品、推薦的語氣、附上的來源都會隨系統和重複詢問而變；API 也無法代表消費者看到的內容。

### 推薦語氣差很多（RQ1, pp. 4–5）

| 指標 | ChatGPT | Gemini | AI Overviews |
| :--- | :--- | :--- | :--- |
| 第一人稱推薦（「我會選……」） | 79% | 7% | 2% |
| 標示某商品「最好」 | 73% | 43% | 48% |
| 追問釐清需求 | 82% | 94% | 97% |
| 依類別分組推薦 | 71% | 65% | 44% |

（比例以有推薦商品的回答為分母，700 / 836 則；出處：Figure 2, pp. 4–5）

### 重複詢問會換商品（RQ1, p. 5）
- 重複詢問時，推薦商品的平均 Jaccard 重疊：AI Overviews **0.421**、Gemini **0.287**、ChatGPT **0.178**。
- ChatGPT 自己三次回答之間的差異，和它與 AI Overviews 之間的差異差不多大。
- 「標示最好」在重複詢問時改變的比例為 27–40%（Introduction, p. 2）。

### 不同系統顯示的來源幾乎不重疊（RQ2, pp. 5–6）
- 同一問題、同一輪，ChatGPT 與 Gemini 平均只共用 **5.4%** 的網域，**76.7%** 的比較完全沒有共同網域。
- ChatGPT 與 AI Overviews 共用 5.2%；Gemini 與 AI Overviews 共用 9.8%。
- 重複詢問會一直出現新來源：ChatGPT 每題看到的不同網域數，從問一次的 2.65 個增加到問三次的 5.56 個。

### 各系統偏好的來源類型不同（RQ2, pp. 6–7）
- ChatGPT 最常出現 techradar.com（13.8%）與 tomsguide.com（12.0%）；Gemini 是 pcmag.com（12.4%）、reddit.com（8.0%）；AI Overviews 是 reddit.com（35.0%）與 youtube.com（30.0%）。
- 前 10 大網域占所有網域出現次數的 18.3%–24.4%；要 55–90 個網域才占一半（Table 1, p. 7）。
- 評論與編輯類來源在 ChatGPT 占 56.7%、Gemini 45.2%、AI Overviews 只有 25.4%（p. 6）。

### API 不能代表消費者介面（RQ3, pp. 7–8）
- 相同問題相隔不到 1 秒送出，ChatGPT 介面與 API 平均只共用 **12.0%** 的網域，Gemini 是 **14.8%**。
- 完全沒有共同網域的配對：ChatGPT 60.9%、Gemini 43.4%。
- ChatGPT API 較常出現 nvidia.com、asus.com 等製造商網站；Gemini API 出現 youtube.com 與 reddit.com 的機率比介面高 44.4 與 29.1 個百分點（p. 7）。

### 顯示的引用只是搜尋結果的一小部分（RQ3, p. 8）
- ChatGPT API 每次搜尋平均回傳 13.48 個網域、37.38 個頁面，最終引用只有 2.62 個網域、3.22 個頁面。
- 只有 27.5% 的回傳網域與 9.5% 的回傳頁面出現在最終引用中。

## 限制與未來方向

### 研究限制（Limitations, pp. 9–10）
- **樣本範圍**：只有 117 則實體商品問題、各問 3 次，並排除太具體或有地理限制的問題。
- **問題來源不具代表性**：LMSYS-Chat-1M 與 WildChat-1M 的使用者偏向科技愛好者，問題多為英文，卻從荷蘭收集回答。
- **系統範圍**：沒有涵蓋 Claude 等其他常用助理；AI Overviews 只在 134 / 351 次搜尋中出現。
- **單一時間點**：模型、搜尋元件與介面會持續改變。
- **無法解釋差異原因**：介面與 API 的模型設定與其他元件可能不同，不能把差異完全歸因於存取方式。
- **來源類型分類未系統驗證**：只抽樣人工檢查，作者視為探索性結果（p. 7）。
- **可能被濫用**：研究結果可能被商業行為者用來優化內容在 AI 建議中的能見度（p. 10）。

### 未來研究方向（Conclusion, p. 10）
1. 檢驗這些模式在不同語言、地點與時間下的變化。
2. 連結到具體的消費者保護與 DSA 義務。
