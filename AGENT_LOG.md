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

## 2026-12-09: Audit of all ten graded questions

- **Asked:**
````text
Read AGENTS.md first. Review the existing website against all ten graded questions and their grading rules. Verify the calculations using the actual dataset, rather than simply reviewing the displayed answers.  Do not redesign the website, replace the charts, change the existing layout, or modify the light and dark mode functionality. Only fix issues that would cause incorrect answers or violate the grading requirements.  General grading rules  Valid sale prices range from $10,000 to $5,000,000, inclusive.  Q2, the first ranking in Q3, and Q9 must use all rows without the price restriction.  Campus area means the university column (11 values).  City means city and state together, such as "Champaign, IL" (18 values).  Days on market is contract_date minus list_date, in days. Only use rows with both dates. A blank date is not zero.  Year and month come from sale_date.  Use the median unless the question specifically asks for the mean.  Keep full numerical precision during calculations and only round displayed results.  Never remove rows because two sales share a street address. listing_id is the key.  When two or more cities or campus areas tie, report all of them.  Question-specific verification  Q1: Verify every city's median sale price and identify the highest.  Q2: Use all rows. Calculate the percentage gap as (mean − median) / median × 100. Verify the explanation for the largest gap.  Q3: Verify both mean sale price rankings, with and without the price restriction. Rank 1 is the highest. Verify all rank changes.  Q4: Verify the percentage change in median sale price from 2024 to 2025, the largest increase, and all decreases.  Q5: Verify median days on market for every campus area and identify the fastest and slowest areas.  Q6: Only include valid-price rows where tax_annual_amount is greater than 0 and strictly less than 10% of sale_price. Divide the sum of qualifying annual taxes by the sum of qualifying sale prices and multiply by 100. Verify the highest and lowest tax burdens.  Q7: Filter by exactly the selected number of bedrooms. Verify every city's median sale price and qualifying sales count.  Q8: Filter by the selected inclusive price range only. Verify every city's median days on market and qualifying sales count.  Q9: Use all rows with a valid sale date for the selected city and year. Display all 12 months, including months with zero sales, and identify the peak month or tied peak months.  Q10: Filter by the selected campus area, inclusive maximum budget, and minimum number of bedrooms. Verify the median distance to campus and qualifying sales count.  Interactive requirements  Both the charts and written answers for Q7–Q10 must update dynamically when visitors change the settings.  All answers must be computed from the actual dataset, not hardcoded.  Q8 and Q10 must accept arbitrary numeric price inputs rather than only preset ranges.  All price ranges and budget limits must include their endpoints.  Q7, Q8, and Q10 must still enforce the $10,000–$5,000,000 price scope, regardless of visitor inputs.  Q9 must not be affected by the price scope.  Unrelated filters must not affect graded answers.  Handle ties, missing values, and empty results appropriately.  Test multiple input combinations, including boundary values.  Final steps  Verify that all ten questions have a chart and a written answer, that key values are accessible through labels or tooltips, and that the website uses at least three different chart types.  Provide a summary of what was verified, any discrepancies found, and any corrections made.  If everything is correct, leave the website unchanged. If corrections are necessary, commit the changes to a new branch and open a pull request into main. Ensure the GitHub Pages deployment workflow remains functional.
````
- **Agent produced:** Added a Q4 diverging percent-change chart with data-derived labels/tooltips, filtered Q5 to valid-price sales, and made tie reporting/ranks explicit for Q1–Q3 and Q6.
- **Checked or changed:** Independently calculated the city/campus results from the CSV and exercised the page with the actual dataset. Q5 originally included 28,042 date-complete sales, 14 outside the valid-price scope; the corrected result uses 28,028 and preserves the same medians and fastest/slowest tie. Verified dynamic Q7–Q10 selections, inclusive $5,000,000 range/budget endpoints, empty and invalid inputs, zero-count months, peak ties, synthetic tied leaders, all ten chart/answer sections, and theme toggling. The Q4 comparison had no chart; the new chart uses the existing campus table values and provides bar tooltips.

## 2026-12-09: Interactive dashboard and responsive controls

- **Asked:**
````text
Read AGENTS.md first. Preserve the existing ten graded questions, calculations, charts, written answers, styling, and layout.

Add the following missing website requirements:

A dashboard with filters for campus area or city, year, number of bedrooms, and price range. Include dynamically updating key numbers for median sale price and total sales.

An interactive map showing campus or city locations. Clicking a location must update the related charts and key numbers.

A distance-to-campus range filter with a draggable minimum/maximum slider and editable number inputs that stay synchronized.

A garage, basement, or fireplace filter with Any, Yes, No, and Unknown options. Treat blank values as unknown.

Shareable filter settings saved in the URL. Opening a copied URL must restore the same filter selections.

A side-by-side comparison allowing visitors to select two cities or campus areas and compare their median sale prices and total sales.

Sortable results tables that allow visitors to sort by clicking column headers.

Verify responsive layouts on desktop, tablet, and phone screens. Ensure there is no horizontal scrolling on mobile.

Preserve the existing light and dark mode toggle and ensure all new charts, maps, tables, and controls remain readable in both modes.

Add a dedicated Data and Methods section explaining the valid-price rule, days-on-market calculation, missing-value handling, and dataset citation.

Keep the general dashboard filters independent of the graded Q1–Q10 answers wherever applying unrelated filters would violate their specific grading rules.

Test all ten website requirements. Do not remove or redesign any existing graded questions.

When finished, commit the changes to a new branch and open a pull request into main.
````
- **Agent produced:** Added an independent, data-derived dashboard with city/campus and year/bedroom/price filters, campus-distance sliders and number inputs, unknown-aware property filters, a clickable coordinate map, shareable URL state, location comparisons, and sortable tables. Added the Data and Methods section and phone-sized chart/map layouts; Q1–Q10 calculations and outputs remain independent of dashboard filters.
- **Checked or changed:** Exercised all ten requested requirements in Playwright against the repository CSV. Verified filter counts and medians against direct row filtering, blank-value counts for all three property attributes, map marker and map-key interactions, URL restoration in a new tab, comparisons, sortable tables, and unchanged Q1–Q10 answers. Checked 1440px desktop, 900px tablet, and 390px phone widths; document width matched the viewport and chart/map containers did not overflow on the phone. Also checked light/dark colors and JavaScript syntax. A file URL cannot load the relative CSV in Chromium, so browser runs injected the same CSV bytes from the repository's public raw-data URL.

## 2026-12-09: Finishing Q1–Q10 chart presentation

- **Asked:**
````text
Proceed with the existing implementation plan, but also include the following requirement:

Chart Finish and Visual Consistency: Review and improve every chart across Q1–Q10 to ensure that:

Every chart has a descriptive title and clearly labeled axes with appropriate units.

All numbers are properly formatted, including currency ($410,000), percentages (7.6%), and large numbers with commas.

Axis labels, tick marks, titles, and legends do not overlap, get truncated, or get cut off on desktop, tablet, or mobile.

Tooltips match the website's existing visual style and display properly formatted values.

All charts automatically adapt to light and dark modes, including text, backgrounds, gridlines, legends, and tooltips.

Chart styling, spacing, typography, and colors remain consistent throughout the website.

Charts remain responsive when filters change or the browser is resized.

Preserve the existing website design, graded-answer logic, calculations, and underlying data. Do not introduce unnecessary redesigns.

Add this requirement to the existing implementation plan and acceptance criteria. Test every chart across desktop, tablet, and mobile in both light and dark modes. Fix any visual or formatting issues before committing the changes and opening the PR into main. When you are done, commit the changes and open a pull request into main.
````
- **Acceptance criteria added:** Supplement the existing dashboard plan so each Q1–Q10 chart has a descriptive title, unit-labeled axes or scale, correctly formatted values, and accessible formatted tooltips; chart text and marks remain readable and non-overlapping in light/dark themes at desktop, tablet, and mobile widths; narrow SVG charts retain their full labels in touch-scrollable frames without causing page-wide horizontal overflow; Q7–Q10 outputs and tooltips update after filter changes and resizing; graded calculations and source data remain unchanged.
- **Agent produced:** Added unit-explicit chart axes/scales, consistent light/dark HTML tooltips with keyboard access, formatted chart values, and narrow-screen horizontal scrolling with a mobile hint. Preserved chart types, layouts, calculations, and source data.
- **Checked or changed:** Exercised all 11 Q1–Q10 chart panels (Q3 has two) at 1440px desktop, 768px tablet, and 390px mobile widths in both themes. Verified titles, axis units, tooltip labels/formatting, zero SVG text overlaps, responsive frame widths, no document overflow on mobile, and dynamic Q7–Q10 redraws under changed inputs. JavaScript parsing and `git diff --check` passed. The browser environment could not resolve the existing Google Fonts request; no site JavaScript errors were observed.

## 2026-12-09: Dashboard finishing touches and user experience

- **Asked:** "Proceed with the existing implementation plan, but also include the following requirement: Finishing Touches and User Experience: Review the entire website to ensure a polished, professional, and consistent user experience. Display a clear, user-friendly loading message or loading indicator while the data is being loaded. Display a friendly empty-state message when the selected filters match no sales. Ensure charts, tables, and key metrics handle empty datasets gracefully without displaying errors, undefined values, or misleading numbers. Set a meaningful browser tab title that reflects the purpose of the campus housing sales dashboard. Ensure consistent wording, capitalization, terminology, punctuation, and formatting throughout all pages, filters, charts, buttons, and navigation elements. Remove all leftover template text, placeholder content, default framework branding, and unfinished elements. Ensure loading and empty-state messages match the website's existing design and work properly in both light and dark modes. Verify that all finishing touches display correctly across desktop, tablet, and mobile devices. Preserve the existing website design, graded-answer logic, calculations, underlying data, and Q1–Q10 functionality. Do not introduce unnecessary redesigns or remove existing features. Add these requirements to the existing implementation plan and acceptance criteria. Test loading states, empty filter results, browser tab titles, and content consistency. Resolve any issues before committing the changes and opening the PR into main. When you are done, commit the changes and open a pull request into main."
- **Acceptance criteria added:** Show an accessible, theme-aware loading state until data is ready; use a clear, consistent empty-state message for no-match selections; keep metrics, charts, and tables free of errors, undefined output, and misleading values when results are empty; set a purpose-specific document title; standardize visible wording and remove starter-template placeholders; and verify the loading/empty states and responsive desktop/tablet/mobile presentation in both themes without changing the existing design, source data, calculations, or Q1–Q10 behavior.
- **Agent produced:** Added a theme-aware, reduced-motion-friendly loading spinner and accessible loading message; standardized empty-result copy across the dashboard and Q7–Q10, preventing empty group medians from appearing as $0; set the browser title to “College-Town Home Sales Dashboard”; and replaced the starter README with project documentation.
- **Checked or changed:** Delayed the CSV response in Playwright and confirmed the loading message/spinner remain visible before data is ready in both themes. Exercised empty dashboard, Q7, Q8, Q9, and Q10 cases; confirmed the dashboard shows a “No matching sales” median, zero sales, a clear chart description, and an empty table message, with no `undefined` values. Verified the tab title, all Q1–Q10 answer outputs, absence of visible starter placeholders, and no horizontal overflow at 1440px desktop, 768px tablet, and 390px mobile widths in light and dark modes. Inline JavaScript parsing and `git diff --check` passed. The only browser console error was the existing Google Fonts request failing DNS resolution; no site JavaScript errors were observed.

## 2026-12-09: Repeated-address data-quality report

- **Asked:** "how does one of these 5 data-quality problems affects the results. 1. Days on market needs both dates, a blank is not zero, and the blanks are not random. 2. The street address is not unique. 3. Some prices are impossible. 4. home_type is wrong more often than it looks. 5. A few values are impossible on their face. Explain how you handled the problem and how it changed your analysis results, if it did. Show the effect with numbers, for example a median, a mean, or a ranking before and after your rule, and include at least one chart or table. When you are done, commit the changes and open a pull request into main."
- **Agent produced:** Added a browser-calculated comparison table for each city and all locations, using the existing $10,000–$5,000,000 valid-price range. It compares all `listing_id`-keyed sales with an intentionally naïve “keep the first CSV row per address” counterfactual, explains why repeated addresses are not deduplicated, and includes the State College 456 E Beaver Ave example. Updated the README and Data and Methods section.
- **Checked or changed:** Independently computed the figures from the CSV: the overall median remains $410,000 after the counterfactual removes 50 eligible sales; State College drops from 1,348 to 1,301 sales and its median rises from $430,000 to $435,000. Ran the report's calculation and rendering functions in Node against the source CSV; verified all 18 city rows plus the overall row, and confirmed the source dataset files were unchanged.

## 2026-12-09: Insights reflections

- **Asked:** "Update the existing reflection section at the bottom of the dashboard. Add a Reflection label, an Insights heading, and an introductory description; preserve the repeated-address data-quality reflection; add the provided coding-agent reflection text in three paragraphs; style both cards consistently and responsively without changing dashboard functionality."
- **Agent produced:** Grouped the existing repeated-address reflection and the new coding-agent reflection under an Insights heading, adding theme-aware card styling while leaving calculations and dashboard functionality unchanged.
- **Checked or changed:** Confirmed the updated page was served successfully and `git diff --check` passed. Verified the three supplied coding-agent paragraphs are present and the existing repeated-address table and handling explanation remain in place.
