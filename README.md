# Google Play Store Analysis


[![Validate notebook](https://github.com/DhiaaHamed/google-play-analysis/actions/workflows/validate.yml/badge.svg)](https://github.com/DhiaaHamed/google-play-analysis/actions/workflows/validate.yml)


**9,659 apps. 33 categories. A reproducible exploration of ratings, pricing, install bands and review sentiment.**


[Read the executed notebook](notebook.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/DhiaaHamed/google-play-analysis/blob/main/notebook.ipynb)


![App categories and rating distribution](categories_and_ratings.png)


## Questions explored


- Which categories appear most often in this sample?
- How do ratings relate to app size and listed price?
- How do reported install bands differ between free and paid apps?
- Does the free/paid sentiment comparison change when every app receives equal weight?

## Key findings

- **9,659 apps** in 33 categories. FAMILY is the largest category (**1,832 apps**), followed by GAME (959) and TOOLS (827).
- Mean rating is **4.17 / 5** across 8,196 rated apps. The 1,463 apps without a rating are excluded, not counted as zero.
- Only **756 apps (7.8%)** are paid, with a median listed price of **$2.99**.
- Free apps have a median install band of **100,000+**, compared with **1,000+** for paid apps.
- The sentiment comparison depends on weighting. Weighting by review, paid apps look more positive (0.218 vs 0.188 polarity). Giving every app equal weight reverses this (0.178 vs 0.199), because only **9 paid apps** have reviews. The free/paid sentiment gap is therefore not a robust result.
