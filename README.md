# 台股 ETF 與個股風險報酬分析 (Taiwan ETF & Stock Risk-Return Analysis)

比較台灣四檔不同類型投資標的（市值型 ETF、高股息 ETF、半導體產業個股）的風險與報酬特性，涵蓋資料取得、清理、統計分析、視覺化到互動式儀表板的完整流程。

## Tableau Dashboard
互動式儀表板展示四檔標的之風險報酬比較、累積報酬與回撤分析。
![ETF Risk-Return Dashboard](https://github.com/user-attachments/assets/5d2a6c95-88bc-453b-98a8-83ef3855481d)
[View Interactive Dashboard](https://public.tableau.com/views/ETF_vs_Stock_Dashboard/sheet3)

## 專案目標
以「風險 vs 報酬」框架比較 ETF 與個股的投資特性，探討高報酬是否伴隨更高風險，以及 ETF 分散化效果是否有效。

## 分析標的
| 代號 | 名稱 | 類型 |
|------|------|------|
| 0056 | 元大高股息 | ETF |
| 006208 | 富邦台50 | ETF |
| 2330 | 台積電 | 個股 |
| 2454 | 聯發科 | 個股 |

## 分析流程
```text
Yahoo Finance API
 ↓
資料取得（yfinance）
 ↓
資料清理與格式整理
 ↓
計算每日報酬率
 ↓
計算風險報酬指標
 ↓
Tableau Dashboard 視覺化
```

## 分析方法
針對 2018–2026 年期間的還原日收盤價，計算以下指標：
- **年化報酬率**：將每日報酬率年化，以比較不同標的長期報酬表現。
- **年化波動率**：以每日報酬率標準差年化，衡量價格波動程度。
- **夏普值**：以無風險利率 0% 假設，衡量單位風險下的超額報酬。
- **最大回撤**：衡量價格從歷史高點下跌至低點的最大幅度。
- **相關性**：計算標的間每日報酬率相關係數。

## 主要發現
1. **報酬與風險高度正相關**：個股報酬高，但波動與回撤也大；ETF 報酬較穩定，且下跌期間具較佳防禦性。
2. **「賺最多」不等於「最有效率」**：報酬最高的 2454，其夏普值反而最低；夏普冠軍是ETF（006208）。
3. **市值型ETF暗藏集中度風險**：006208 與台積電相關性高達 0.90（台積電占比較高），呈現「名義分散、實質集中」。
4. **市場下跌期間 ETF 防禦性較佳**：2022 年市場回落期間，個股最大回撤接近 −50%，ETF 約為 −27%～−34%。

## 技術與資料來源
- **Programming**：Python（pandas、NumPy）
- **Visualization**：Seaborn、Matplotlib
- **Data Source**：Yahoo Finance（yfinance）
- **Dashboard**：Tableau Public

## 專案結構
```
etf-stock-analysis/
├── ETF_analysis.ipynb           # 資料取得、清理、EDA、風險指標計算
├── prepare_tableau_data.ipynb   # 整理 Tableau 使用資料
├── data/
│   ├── raw/                     # 原始股價資料
│   └── processed/               # 清理後資料與計算指標
└── README.md
```
