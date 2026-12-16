# Airbnb Pricing in Washington, DC (R + Quarto)

**Course:** OPAN 6606 Programming I and OPAN 6601 Statistics, Georgetown MSBA (Fall 2026)
**Team 3:** Hafsa Hayat, Alexandra Lailas, Tariq Firozvi, Darius Kamrad

## The question
What drives the nightly price of an Airbnb listing in Washington, DC, and which neighborhood and room-type combinations are worth an investor's attention?

## What we did (in R, tidyverse)
- Joined listings and reviews data (1,931 listings) and cleaned it: blank room types, bathroom text such as "1.5 shared baths" converted to numbers, and missing values removed, leaving 1,830 listings.
- Explored prices by neighborhood and room type. Prices range from $10 to $50,000, so the distribution is heavily right-skewed with extreme outliers.
- Wrote a **confidence-interval function** and ran a **one-sided t-test** to check whether the average price exceeds $200.
- Compared **simple linear regressions** for each predictor (by R² and residual standard error), then fit a **multiple regression** and checked residual plots and **multicollinearity**.

## Key findings
- Average nightly price is **$222.50**, with a 95% CI of **$146.87–$298.12**. We could not conclude the true average is above $200 (one-sided p ≈ 0.28).
- **Room type** is the single best predictor of price. The full model explains about **18.7%** of price variation (adjusted R² 0.179).
- The "highest-priced" combination (Kalorama Heights hotel rooms) rests on just **two $50,000 listings**, so it shouldn't drive investment decisions.
- **Georgetown entire homes** show the most price variability. **Beds and accommodates** are highly correlated (r ≈ 0.77).
- **Recommendation:** focus on neighborhood and room-type combinations with enough listings to trust, and weigh price *and* variability.

## Files
| File | Contents |
|---|---|
| `Airbnb_DC_Analysis.qmd` | Quarto report source (R code and write-up) |
| `data/Listings.csv`, `data/Reviews.csv` | Course-provided listing and review data |

**Run it:** open the `.qmd` in RStudio with the `data/` folder alongside, then click Render.
