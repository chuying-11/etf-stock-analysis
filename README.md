# 台股 ETF 與個股風險報酬分析 (Taiwan ETF & Stock Risk-Return Analysis)

比較台灣四檔不同類型投資標的（市值型 ETF、高股息 ETF、半導體產業個股）的風險與報酬特性，透過 Python 進行資料處理與量化分析，並使用 Tableau 建立互動式風險報酬儀表板。

## Tableau Dashboard
互動式儀表板展示四檔標的的累積報酬、風險報酬特性與關鍵指標總表。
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
風險報酬指標計算
 ↓
Tableau Dashboard 視覺化
```

## 分析方法
針對 2018–2026 年期間的還原日收盤價，計算以下指標：
- **年化報酬率**：將每日報酬率年化，以比較不同標的長期報酬表現。
- **年化波動率**：以每日報酬率標準差年化，衡量價格波動程度。
- **夏普值**：假設無風險利率為 0%，衡量每承擔一單位波動所獲得的報酬。
- **最大回撤**：衡量價格從歷史高點下跌至低點的最大幅度。
- **相關性**：計算標的間每日報酬率相關係數。

## 主要發現
1. **報酬與風險高度正相關**：個股報酬高，但波動與回撤也大；ETF 報酬較穩定，且下跌期間具較佳防禦性。
2. **「賺最多」不等於「最有效率」**：報酬最高的 2454，其夏普值反而最低；夏普冠軍是ETF（006208）。
3. **市值型ETF暗藏集中度風險**：006208 與台積電相關性高達 0.90（台積電占比較高），呈現「名義分散、實質集中」。
4. **市場回落期間 ETF 展現較佳抗跌能力**：2022 年市場回落期間，個股最大回撤接近 −50%，ETF 約為 −27%～−34%。

## 技術與資料來源
- **Programming**：Python（pandas、NumPy）
- **Data Analysis**：報酬率計算、風險指標分析、相關性分析
- **Visualization**：Matplotlib、Seaborn
- **Dashboard**：Tableau Public
- **Data Source**：Yahoo Finance API（yfinance）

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
