# AnalystLab-Africa-week-1-assessment

# What this package contains
- Power Query M query templates in `PowerQuery/`.
- DAX measures, calculated columns and a Calendar table in `DAX/`.
- Reproducible aggregate tables in `AnalysisOutputs/`.
- Four-page report
- # Verified source facts
- Listings: 279,712 rows; 279,712 unique listing IDs.
- Reviews: 1,048,575 rows; 1,048,575 unique review IDs.
- Unique listings represented in Reviews: 32,737.
- Unmatched review listing IDs: 0.
- Review date range: 2009-06-30 to 2021-02-13.
- Missing listing price: 113.
- # Setup
1. Download `Listings.csv` and `Review.csv`
2. Clean and standardized data with Excel
3. Open Power BI Desktop and select **Get data > Text/CSV**. You may import both CSVs directly.
4. Name the resulting queries exactly `Listings` and `Reviews`.
6. Create the relationship `Listings[listing_id]` 1-to-many `Reviews[listing_id]`, single direction. This creates DAX measures an columns for visualization. 
7. Validate codes with SQL.
# Important analytical caveats
- The source Listings table does not contain a currency-code column. City prices are shown as within-city price distributions and indices. Do not label them with inferred currency codes or compare raw prices across cities until currency is verified from the source documentation.
- `district` is missing in approximately 86.77% of listings. Use `neighbourhood` as the primary geographic grouping.
- Host response and acceptance rates are missing in approximately 46.04% and 40.43% of listings. Always show coverage beside averages.
- Reviews has no review text or individual star rating. Use Listings[`review_scores_rating`] for listing-level review scores; use Reviews for volume and time trends.
- The review extract ends on 2021-02-13, so its final year is partial. It contains 1,048,575 data rows, very close to Excel’s worksheet row limit; verify against the original provider export if completeness is critical.
# Deductions/Recommendations
Priority 1
Develop a city and neighbourhood market-selection strategy
Do not enter a market based on listing volume alone. Compare supply, demand, competitive density, regulations and neighbourhood-level pricing.

Priority 2
Build a differentiated property portfolio
Evaluate entire homes, villas and townhouses as potential premium offerings, while retaining apartments as a mainstream category. Validate the economics before acquisition.

Priority 3
Adopt data-driven pricing
Benchmark prices against comparable properties in the same city and neighbourhood. Introduce seasonal pricing when booking data is available.

Priority 4
Improve guest experience and retention
Monitor ratings, review volumes, communication and cleanliness. Use actual guest comments to identify service failures.

Priority 5
Strengthen host operational performance
Improve response and acceptance rates through automation, training and performance monitoring.
