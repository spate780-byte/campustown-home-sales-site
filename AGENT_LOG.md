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
