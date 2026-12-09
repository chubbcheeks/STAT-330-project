# Olist Sales Case Study

Natalie Ang and Caleb Miramontes

Install Quarto and R with the R packages knitr and rmarkdown. From this folder run
Rscript --vanilla analysis.R for the analysis and verification assertions, then
quarto render to rebuild the website in docs/.

The included data come from the [Olist public dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce/data).
Download the orders, order items, products, and order reviews CSVs from that page
if replacing the inputs. Place the first three in data/ with their original
filenames. From the reviews CSV, export just the columns review_id, order_id,
review_score, and review_answer_timestamp to data/review_scores.csv. Review
comments and customer-level tables are unnecessary for the analysis.

For GitHub Pages, publish the repository's main branch from /docs.
