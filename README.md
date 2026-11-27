# 📣 Store Campaign Performance (Power BI)

## 📥 Downloads

| File | Description |
| --- | --- |
| [📊 Store Campaign Performance.pbix](./Store%20Campaign%20Performance.pbix) | Interactive report for Power BI Desktop |

## 🖼️ Screenshots

### 1. Overview
![Overview dashboard](./overview.jpg)

### 2. Ad Performance
![Ad Performance dashboard](./ad%20performance.jpg)

### 3. Ads Cost & Return
![Ads Cost & Return dashboard](./ads%20cost%20%26%20return.jpg)

An interactive Power BI report comparing marketing campaigns across Facebook, Instagram, and Pinterest. It tracks the path from impressions to conversions and shows where ad spend generated the most conversion value.

## 🎯 Objective

- Which channels account for the most spend, and how does that compare with their share of conversion value?
- Which channels and ad types turn clicks into conversions most effectively?
- Where is it worth testing a budget change, based on cost per conversion and ROAS?

## 📦 Dataset

The [Marketing Campaign Analysis dataset](https://datadna.onyxdata.co.uk/playground/2024-05-marketing-campaign-analysis/) from Onyx Data contains **9,900 records and 18 columns**, covering **1 March to 30 November 2023**. It includes three seasonal campaigns across Facebook, Instagram, and Pinterest.

**Key fields:** date, campaign, channel, ad type, device, impressions, clicks, conversions, ad spend, and conversion value. The original Excel workbook includes a data dictionary.

## 🧱 Model & DAX

**Model:** The campaign performance table contains the ad metrics. A dedicated date table (`DimDate`) supports monthly trends and date filtering.

**Core measures:** `Impressions`, `Clicks`, `Conversions`, `Spend`, and `Conversion Value`.

**Calculated measures:** `CTR` = clicks ÷ impressions; `CVR` = conversions ÷ clicks; `CPC` = spend ÷ clicks; `CPA` = spend ÷ conversions; `ROAS` = conversion value ÷ spend. Each ratio uses totals under the current filters rather than averaging row-level rates.

## 📊 Dashboard (3 pages)

1. **Overview:** Headline KPIs, monthly trends, and a comparison of spend share and conversion value share by channel.
2. **Ad Performance:** Impression-to-conversion funnel, CTR and CVR by channel, conversions and CVR by ad type, and monthly CTR by device.
3. **Ads Cost & Return:** Cost and conversion value per conversion by channel, plus monthly ad spend and ROAS.

## 💡 Key Insights

- **Overall:** The campaigns generated **£1.73M in recorded conversion value** on **£163.25K in ad spend**, for an overall **10.61× ROAS**.
- **Facebook:** It accounted for **43.9% of ad spend** but only **23.8% of conversion value**. Compare Facebook’s cost per conversion across ad types before reallocating budget.
- **Pinterest:** It had the lowest CTR (**0.99%**) but recorded **26.81 conversions per 100 clicks**, the highest ratio of the three channels. It also had the highest ROAS (**22.47×**). Test a small budget increase and monitor both ROAS and conversion volume.
- **September:** It had the highest monthly spend (**£27.06K**) and lowest monthly ROAS (**8.73×**). Check the channel and campaign mix before drawing conclusions about what drove the result.

## 🚀 Open it

View the three screenshots on GitHub. To explore the interactive report, download the .pbix file from the Downloads section and open it in Power BI Desktop.

## 📁 Structure

- `README.md`: project overview, metric definitions, and findings
- `Store Campaign Performance.pbix`: interactive Power BI report
- `overview.jpg`: Overview page
- `ad performance.jpg`: Ad Performance page
- `ads cost & return.jpg`: Ads Cost & Return page

## ✅ Conclusion

The report shows why ad spend, conversion volume, and ROAS should be read together. The next step is to test a small Pinterest budget increase and investigate which campaigns contributed to Facebook’s lower return before making a larger shift.
