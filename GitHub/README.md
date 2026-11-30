# Replication of Hamermesh and Parker (2005): Beauty in the Classroom

Problem Set 3, Empirical Methods (University of Zurich, HS 2026)
Chantal Wolf, Julius Moser, Marco Masoch

## Data

`TeachingRatings` from the R package `AER`: 463 courses taught by 94 instructors at the University of Texas at Austin, 2000–2002. The code loads it with `data("TeachingRatings", package = "AER")`. A copy is saved in `data/TeachingRatings.csv`. The authors did not publish a replication package, so all code here is our own.

## Files

```
├── README.md
├── EM_PS3_complete.Rmd        all R code (replication, critical evaluation, extension)
├── EM_PS3_complete.tex        LaTeX source of the report
└── data/TeachingRatings.csv   the data
```

## How to run

Requires R (we used 4.5.1) with the packages `AER`, `sandwich`, `lmtest` and `rmarkdown`.

Knit `EM_PS3_complete.Rmd` (in RStudio: click *Knit*). This reproduces all tables and figures of the report and also writes `tables/extension.tex` and `figures/jackknife.pdf`. The code only uses relative paths. The results in the report were copied from this output.
