# Spending to Survive: How Cash and R&D Evolved in America's Biggest Biotech Hub

**BA777 · Team B03 · Boston University Questrom School of Business · Fall 2026**

Team: Pakaporn (Zoe) Leetrairong · Adrian Marcell · Alicia Mora · Alejandra Hurtado Burghardt · Sharanya Srinivas

## Final report

[**B03-Spending-to-Survive.ipynb**](B03-Spending-to-Survive.ipynb): the full analysis notebook, with data cleaning and analysis in BigQuery SQL, findings, conclusions, references and the generative AI disclosure.

## Dashboard

- Team website: https://spending-to-survive.vercel.app/
- Tableau workbook: https://us-east-1.online.tableau.com/#/site/msbafall2026/workbooks/6206296/views

## Summary

Many Massachusetts biotechs spend years funding research before they earn revenue. We measured how long each company's cash could cover its R&D spending (R&D runway = unrestricted cash ÷ R&D expense) and compared it over time, by company size and by Flagship Pioneering affiliation.

- Statewide cash peaked at $39.6B in 2021 and fell to $20.1B by 2024, while R&D kept rising until 2023.
- In 2025, 51% of Massachusetts biotechs with comparable filings held less than one year of R&D in cash.
- Small, mid and large companies had similar median runways, so size is not a shortcut for funding risk.
- Flagship-founded companies held more cash (median $81.8M vs. $63.9M) but had shorter runways (4.08 vs. 4.83 quarters), because they spend more on research.

## Data

SEC Financial Statement Data Sets, 2016 Q1 to 2026 Q3 (sub, num and tag tables), filtered to pharmaceutical and biotech filers (SIC 2834 and 2836) with a Massachusetts business address and original 10-K and 10-Q filings: 4,868 filings from 244 companies. Source: https://www.sec.gov/data-research/sec-markets-data/financial-statement-data-sets
