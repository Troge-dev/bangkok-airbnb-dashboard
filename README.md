# Bangkok Airbnb Market Analytics Dashboard

**Understanding Bangkok's Airbnb Market: Listing Price Patterns and Guest Review Sentiment**  
DS312 Data Mining & Applications Final PIT — Group 5 (BS Data Science 3A)  
Author: Rogelio Q. Mandamian III (DS3A, Group 5)

## Live Dashboard

- **Interactive Dashboard (GitHub Pages):** [https://troge-dev.github.io/bangkok-airbnb-dashboard/](https://troge-dev.github.io/bangkok-airbnb-dashboard/)
- **Source HTML:** [`index.html`](index.html)

No Microsoft or GitHub account is required to view or interact with the dashboard.

## Dashboard Views & Headline Metrics

The interactive dashboard organizes the verified Phase 2 and Phase 4 analytics into three views:

1. **Market Overview:** Bangkok 50-district interactive choropleth map, room-type breakdown, price-tier distribution, Top 10 districts by listing count and median price, and Jan–Dec review seasonality.
2. **Price Insights:** Model benchmark comparison (Baseline, Ridge Regression, Random Forest), prediction error by price tier, Random Forest feature importance, and linear price associations.
3. **Guest Reviews:** Yearly VADER sentiment trend, negative review keyword log-odds, district price vs. complaint share scatter analysis, and top negative complaint bigrams.

### Verified Key Metrics

| Metric | Value |
| :--- | :--- |
| Nightly Population Listings | 23,038 |
| Median Asking Price | THB 1,750 |
| Scored English Reviews | 456,247 |
| Positive / Negative Share | 96.11% Positive / 2.30% Negative |
| Random Forest Test MAE | THB 928.90 (+34.21% vs. Baseline) |
| Test Log-Scale R^2 | 0.5831 |

## Standalone Vector SVG Statistics (`svg/`)

All 16 publication-ready vector SVG figures are included in [`svg/`](svg/):

| # | Figure | Repo File | Live SVG URL |
| :- | :--- | :--- | :--- |
| 01 | Headline Market KPIs | [`01_kpi_market_overview.svg`](svg/01_kpi_market_overview.svg) | [View SVG](https://troge-dev.github.io/bangkok-airbnb-dashboard/svg/01_kpi_market_overview.svg) |
| 02 | Room Type Mix | [`02_room_type_mix.svg`](svg/02_room_type_mix.svg) | [View SVG](https://troge-dev.github.io/bangkok-airbnb-dashboard/svg/02_room_type_mix.svg) |
| 03 | Top 10 Districts by Median Price | [`03_top10_districts_price.svg`](svg/03_top10_districts_price.svg) | [View SVG](https://troge-dev.github.io/bangkok-airbnb-dashboard/svg/03_top10_districts_price.svg) |
| 04 | Observed Price Band Distribution | [`04_price_band_distribution.svg`](svg/04_price_band_distribution.svg) | [View SVG](https://troge-dev.github.io/bangkok-airbnb-dashboard/svg/04_price_band_distribution.svg) |
| 05 | Monthly Review Seasonality (Jan–Dec) | [`05_monthly_review_seasonality.svg`](svg/05_monthly_review_seasonality.svg) | [View SVG](https://troge-dev.github.io/bangkok-airbnb-dashboard/svg/05_monthly_review_seasonality.svg) |
| 06 | Bangkok Map: Median Price by District | [`06_map_bangkok_price.svg`](svg/06_map_bangkok_price.svg) | [View SVG](https://troge-dev.github.io/bangkok-airbnb-dashboard/svg/06_map_bangkok_price.svg) |
| 07 | Bangkok Map: Mean VADER Sentiment | [`07_map_bangkok_sentiment.svg`](svg/07_map_bangkok_sentiment.svg) | [View SVG](https://troge-dev.github.io/bangkok-airbnb-dashboard/svg/07_map_bangkok_sentiment.svg) |
| 08 | Bangkok Map: Random Forest Error % | [`08_map_bangkok_rf_error.svg`](svg/08_map_bangkok_rf_error.svg) | [View SVG](https://troge-dev.github.io/bangkok-airbnb-dashboard/svg/08_map_bangkok_rf_error.svg) |
| 09 | Price Model Comparison (MAE) | [`09_model_comparison_mae.svg`](svg/09_model_comparison_mae.svg) | [View SVG](https://troge-dev.github.io/bangkok-airbnb-dashboard/svg/09_model_comparison_mae.svg) |
| 10 | Prediction Error by Price Tier | [`10_error_by_price_tier.svg`](svg/10_error_by_price_tier.svg) | [View SVG](https://troge-dev.github.io/bangkok-airbnb-dashboard/svg/10_error_by_price_tier.svg) |
| 11 | Random Forest Feature Importance | [`11_rf_feature_importance.svg`](svg/11_rf_feature_importance.svg) | [View SVG](https://troge-dev.github.io/bangkok-airbnb-dashboard/svg/11_rf_feature_importance.svg) |
| 12 | Linear Price Associations | [`12_linear_price_associations.svg`](svg/12_linear_price_associations.svg) | [View SVG](https://troge-dev.github.io/bangkok-airbnb-dashboard/svg/12_linear_price_associations.svg) |
| 13 | Yearly Sentiment Trend (Zoomed) | [`13_sentiment_trend_zoomed.svg`](svg/13_sentiment_trend_zoomed.svg) | [View SVG](https://troge-dev.github.io/bangkok-airbnb-dashboard/svg/13_sentiment_trend_zoomed.svg) |
| 14 | Negative Review Keywords (Log-Odds) | [`14_negative_keywords_logodds.svg`](svg/14_negative_keywords_logodds.svg) | [View SVG](https://troge-dev.github.io/bangkok-airbnb-dashboard/svg/14_negative_keywords_logodds.svg) |
| 15 | District Median Price vs. Complaint Share | [`15_district_price_vs_complaints.svg`](svg/15_district_price_vs_complaints.svg) | [View SVG](https://troge-dev.github.io/bangkok-airbnb-dashboard/svg/15_district_price_vs_complaints.svg) |
| 16 | Top Negative Complaint Bigrams | [`16_negative_complaint_bigrams.svg`](svg/16_negative_complaint_bigrams.svg) | [View SVG](https://troge-dev.github.io/bangkok-airbnb-dashboard/svg/16_negative_complaint_bigrams.svg) |
