# A Hong Kong Five-Factor Asset Pricing Model

This project is a public-data first pass at replicating Fama and French (2015) for Hong Kong Main Board ordinary shares. The write-up knits to `index.html`.


Questions:

The note asks whether the Fama and French (2015) five-factor model describes average returns on currently listed Hong Kong Main Board stocks, whether HML is redundant once profitability and investment factors are included, and whether the five-factor intercepts on the test portfolios are jointly zero.


Data Source:

This pass uses public data only. The universe is the current HKEX List of Securities, filtered to HKD Main Board ordinary shares. Prices and annual accounts come from Yahoo Finance. The risk-free rate is the Hong Kong Monetary Authority 1-month HIBOR.

This is a currently listed sample, not a point-in-time sample. Firms that delisted or left the Main Board are missing, so average returns are biased upward. Compustat Global through WRDS may be added later to include delisted firms; it is not a source for this pass.

Only each firm’s primary ordinary share is kept. The market return is a value-weighted Hong Kong market return; the Hang Seng Index is not used as the market. Banks are kept in the market portfolio but excluded from the book-to-market, profitability, and investment sorts.


Methods:

Monthly 2×3 sorts on size with book-to-market, operating profitability, and investment, following Fama and French (2015) as closely as the public data allow. The note reports factor returns, test portfolios, a spanning test for whether HML is redundant, and a GRS test.


Data Source Websites:

HKEX List of Securities
https://www.hkex.com.hk/eng/services/trading/securities/securitieslists/ListOfSecurities.xlsx

Yahoo Finance
https://finance.yahoo.com/

Hong Kong Monetary Authority (1-month HIBOR)
https://apidocs.hkma.gov.hk/documentation/market-data-and-statistics/monthly-statistical-bulletin/er-ir/hk-interbank-ir-daily/


Downloaded `cache/` files and any licensed extracts are not included in this repository. The first knit needs an internet connection to fill the cache; later knits can reuse it.


Knit:

From the folder that contains the R Markdown file, run:

```r
rmarkdown::render("ff5_hk.Rmd", output_format = "html_document", output_file = "index.html")
```

The knitted `index.html` is the file to publish on the project GitHub Pages site.


Copyright:

Copyright © 2026 Fan King Yeung Ivan. All rights reserved.
