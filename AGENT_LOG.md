# Agent log

Add a dated entry each time you work with your AI coding agent, with the newest entry at the bottom. Each entry records what you asked the agent, what it produced, and what you checked or changed. Paste your key prompts in exactly as you typed them. Include at least one time the agent got something wrong, and how you caught it.

Copy this outline for each entry:

```markdown
## YYYY-MM-DD: What you worked on

- **Asked:** "Paste your prompt here."
- **Agent produced:** What it made or changed.
- **Checked or changed:** How you checked it, and what you fixed.
```

## 2026-12-09: Campus-area property tax burden

- **Asked:** "Q6. For each campus area, what is the total annual property tax as a percent of the total sale price? Add up tax_annual_amount and add up sale_price for the campus area, then divide the first sum by the second. Use rows with a valid price and a tax_annual_amount greater than 0 and less than 10% of the sale price. A few tax amounts are obvious errors (one is $1,000,000,000), and a single one would distort a sum. Which campus area has the highest tax burden, and which has the lowest? When you are done, commit the changes and open a pull request into main."
- **Agent produced:** Added the Q6 ranking, totals, qualifying-sale counts, burden percentages, and filtering definition to the site; values are calculated in the browser from the CSV.
- **Checked or changed:** The first scratch calculation used all positive prices. I caught that this disagreed with the site's established valid-price range ($10,000–$5,000,000), recalculated with that range, and applied it consistently. The $1 billion tax error is also excluded by the <10%-of-price rule.

## 2026-12-09: Campus-area tax burden scatter plot

- **Asked:** "Q6. For each campus area, what is the total annual property tax as a percent of the total sale price? Add up tax_annual_amount and add up sale_price for the campus area, then divide the first sum by the second. Use rows with a valid price and a tax_annual_amount greater than 0 and less than 10% of the sale price. A few tax amounts are obvious errors (one is $1,000,000,000), and a single one would distort a sum. Which campus area has the highest tax burden, and which has the lowest? make a scatter plot. When you are done, commit the changes and open a pull request into main."
- **Agent produced:** Added an accessible scatter plot with one point per campus area, using the same filtered totals as the Q6 table.
- **Checked or changed:** Recomputed all campus totals from rows with prices from $10,000 to $5,000,000 and annual tax above $0 and below 10% of price. The 34,683 qualifying rows show the highest burden in University of Illinois Urbana-Champaign (1.93%) and the lowest at Purdue University (0.63%).

## 2026-12-09: Dynamic Q7 bedroom medians

- **Asked:** "Q7 to Q10 depend on settings a visitor chooses, such as a number of bedrooms or a price range. For these four, the chart and the written answer must both update when the settings change. Graders will check Q7 to Q10 at settings of their own choosing, so the site must compute the answers from the data rather than show fixed numbers. Q7 to Q10 can have their own controls or reuse the site's filters, as long as a grader can set each input the question names. Q7. For a selected number of bedrooms (exactly that number), which city has the lowest median sale price? Show every city's median sale price and number of sales for that bedroom count. create a horizontal bar chart. When you are done, commit the changes and open a pull request into main."
- **Agent produced:** Added a data-derived exact-bedroom selector for Q7, with dynamic city medians, sale counts, lowest-city answer, horizontal bar chart, and table. The calculation uses the site's existing $10,000–$5,000,000 valid-price range.
- **Checked or changed:** Executed the page's JavaScript with a lightweight DOM harness and compared results with the CSV for 2, 3, and 34 bedrooms. The answer, chart, and table updated together in all three cases; city counts matched the qualifying sales.

## 2026-12-09: Making Q7 easier to find

- **Asked:** "when i opened the website url i didn't see Q7 so do the whole thing again like this Q7 depends on settings a visitor chooses, such as a number of bedrooms or a price range. For this the chart and the written answer must both update when the settings change. Graders will check Q7 at settings of their own choosing, so the site must compute the answers from the data rather than show fixed numbers. Q7 can have its own controls or reuse the site's filters, as long as a grader can set each input the question names. Q7. For a selected number of bedrooms (exactly that number), which city has the lowest median sale price? Show every city's median sale price and number of sales for that bedroom count. create a horizontal bar chart. When you are done, commit the changes and open a pull request into main."
- **Agent produced:** Added a prominent header link that jumps directly to the existing dynamic Q7 bedroom report.
- **Checked or changed:** Confirmed the source contains Q7 and the Pages deployment for the current main commit succeeded. The live URL could not be resolved from this environment, so direct visual verification was unavailable.

## 2026-12-09: Dynamic Q9 monthly sales

- **Asked:** "Q9 depends on settings a visitor chooses, such as a number of bedrooms or a price range. For this, the chart and the written answer must both update when the settings change. Graders will check Q9 at settings of their own choosing, so the site must compute the answers from the data rather than show fixed numbers. Q9 can have its own controls or reuse the site's filters, as long as a grader can set each input the question names. Q9 uses all rows, as it says. Q9. For a selected city and year, how many sales were recorded in each month, January to December? Use all rows with a sale date. Identify the month with the most sales. make a line chart. When you are done, commit the changes and open a pull request into main."
- **Agent produced:** Added city and year selectors for Q9, with monthly counts calculated from all CSV rows with a sale date, a line chart, a dynamically updated answer identifying the busiest month or months, and a twelve-month count table. Added a header link so visitors can jump to Q9.
- **Checked or changed:** Checked JavaScript syntax and diff formatting. Exercised the Q9 calculations and renderer against the CSV for different city/year selections; the chart, answer, and all 12 table counts matched direct counts from the data.

## 2026-12-09: Dynamic Q10 campus distances

- **Asked:** "Q10 depends on settings a visitor chooses, such as a number of bedrooms or a price range. For this, the chart and the written answer must both update when the settings change. Graders will check Q10 at settings of their own choosing, so the site must compute the answers from the data rather than show fixed numbers. Q10 can have their own controls or reuse the site's filters, as long as a grader can set each input the question names. For Q10, let visitors enter any amount (for example with number inputs), not only a few preset ranges. Ranges and limits include their end values, so a maximum budget of $400,000 includes a $400,000 sale. In Q10 the price scope still applies, so a sale above $5,000,000 is never counted, even if a visitor types a higher amount. Q10. For a selected campus area, maximum budget, and minimum number of bedrooms, what is the median distance to campus (miles_to_campus), and how many sales meet the conditions? make a histogram. When you are done, commit the changes and open a pull request into main."
- **Agent produced:** Added campus-area, maximum-budget, and minimum-bedroom controls for Q10. The written median/count and one-mile distance histogram are calculated from the CSV and update on input; entered budget is inclusive and capped by the site's $5,000,000 valid-price maximum.
- **Checked or changed:** Checked JavaScript syntax, diff formatting, and Q10 calculations against the CSV. Synthetic cases confirmed the $400,000 and $5,000,000 endpoints, minimum bedrooms, exclusion of prices above $5,000,000, and assignment to the correct distance bin. My first boundary-test expectation omitted another qualifying $10,000 sale; comparing the fixture to the stated minimum price caught and corrected the test expectation.
