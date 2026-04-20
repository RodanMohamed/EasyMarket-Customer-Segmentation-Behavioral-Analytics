# 🛍️ EasyMarket – Customer Segmentation & Behavioral Analytics

## 📌 Overview

**EasyMarket** is a customer intelligence dashboard suite designed to segment customers, identify purchasing patterns, and uncover key drivers of campaign engagement and spending behavior. This project helps marketing teams answer critical questions like:

- Which customer segments respond best to specific campaigns?
- What factors (income, family status, education) influence purchase amounts?
- How do demographics correlate with product preferences?

The dashboards combine **descriptive statistics** with **influencer analysis** to enable data-driven marketing strategies.

---

## 📁 Dashboard Components

| Dashboard | Description |
|-----------|-------------|
| `campaign_influencers.png` | Identifies top segments influencing **Campaign6** acceptance (e.g., income ≤ $44,051, single, 1 kid at home). Shows lift factors (up to 1.93x). |
| `product_spend_influencers.png` | Reveals what drives higher spending across products (e.g., no kids = +$348 avg spend, PhD = +$186, income increase of $25K = +$128). |
| `customer_overview.png` | Provides KPIs: 2.24K customers, $52.25K avg income, 21 complaints, 57.19 avg age. Includes education distribution and income bin analysis. |

---

## 🔍 Key Insights

### 🎯 Campaign6 Influencers (Top Segments)
- **Income ≤ $44,051** → **1.93x** more likely to accept Campaign6
- **Single** customers → **1.45x** more likely
- **1 child at home (Kidhome = 1)** → significant positive influence
- *Bottom line*: Target lower-to-moderate income, single customers with children for this campaign.

### 💰 Drivers of Higher Spending (All Products)
| Factor | Average Spend Increase |
|--------|------------------------|
| No children (Kidhome = 0) | **+$348** |
| Education = PhD | **+$186** |
| Every +$25K in income | **+$128** |

> *Actionable takeaway*: High-income, highly educated customers without children are your highest-value segment for cross-selling.

### 📊 Customer Profile Snapshot
- **Total Customers**: 2,240
- **Average Income**: $52,250
- **Average Age**: 57 years
- **Total Complaints**: 21 (low, indicating general satisfaction)
- **Dominant Education**: Graduation (1,127 customers), followed by Basic (486)

### 📈 Income Distribution
- Majority of customers fall into **0–200K** (801) and **200K–400K** (797) income bins.
- Very few high-income outliers (>800K).

### 🎓 Education Breakdown
- Graduation: 1,127
- PhD: 203
- Master: 370
- Basic: 486

---

## 🛠️ Tools & Techniques Used

- **Visualization**: Power BI
- **Analytics**: Influencer analysis (key drivers), segmentation, lift calculation
- **Data Processing**: SQL for binning and aggregation
- **Repository**: GitHub

---


