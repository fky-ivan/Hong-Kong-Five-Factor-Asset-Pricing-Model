# A Hong Kong Five-Factor Asset Pricing Model

This project’s main note is a WRDS Compustat Global replication of Fama and French (2015) for Hong Kong HKD ordinary shares, including securities that later became inactive. The main write-up is `ff5_hk_wrds.Rmd`, and it is the note intended for `index.html`.

The earlier public-data note is kept as a side draft. Its source is `ff5_hk_public.Rmd`, and its knitted page is kept as `ff5_hk_public.html`, not as the homepage.


Questions:

The main note asks whether the Fama and French (2015) five-factor model describes average returns on Hong Kong HKD ordinary shares, including inactive securities, whether HML or SMB is redundant once profitability and investment factors are included, and whether the five-factor intercepts on the test portfolios are jointly zero.


Data Source:

Prices, annual accounts, and the security master for the main note are WRDS Compustat Global. The universe is the Compustat Global security master, including active and inactive securities. The risk-free rate is the Hong Kong Monetary Authority 1-month HIBOR.

The return sample starts in July 1997. Inactive securities are included, and no delisting return is invented. Exchange code 170 does not by itself separate the Main Board from GEM. The GEM and RMB stock-code ranges are applied only when the Compustat ticker is numeric.

The market return is a value-weighted Hong Kong market return; the Hang Seng Index is not used as the market. Banks, identified by Compustat SIC 6000–6199, are kept in the market portfolio but excluded from the book-to-market, profitability, and investment sorts.


Methods:

Monthly 2×3 sorts on size with book-to-market, operating profitability, and investment, following Fama and French (2015). The size breakpoint is the median June market equity of the large-stock group. The note reports factor returns, test portfolios, spanning tests for whether HML or SMB is redundant, and a GRS test.


Data Source Websites:

WRDS Compustat Global
https://wrds-www.wharton.upenn.edu/pages/grid-items/compustat-global-wrds-basics/

Hong Kong Monetary Authority (1-month HIBOR)
https://apidocs.hkma.gov.hk/documentation/market-data-and-statistics/monthly-statistical-bulletin/er-ir/hk-interbank-ir-daily/


Licensed WRDS extracts are cached locally under `data/` and are not included in this repository. A knit that has to query WRDS needs `WRDS_USER` and `WRDS_PASSWORD` in a local `.Renviron`.


Earlier public-data draft:

`ff5_hk_public.Rmd` is the earlier public-data first pass. That draft uses the current HKEX List of Securities, filtered to HKD Main Board ordinary shares, and Yahoo Finance prices and annual accounts. It is a currently listed sample, and it is not the main note. Its knitted page is `ff5_hk_public.html`.


Knit:

From the folder that contains the R Markdown files, knit the main WRDS note to `index.html`:

```r
rmarkdown::render("ff5_hk_wrds.Rmd", output_format = "html_document", output_file = "index.html")
```

Knit the earlier public-data draft to `ff5_hk_public.html`:

```r
rmarkdown::render("ff5_hk_public.Rmd", output_format = "html_document", output_file = "ff5_hk_public.html")
```

The knitted `index.html` is the file intended for the project GitHub Pages homepage.


Copyright:

Copyright © 2026 Fan King Yeung Ivan. All rights reserved.
