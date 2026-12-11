# Finding Forever Homes
### A Data-Driven Analysis of Dog Adoption Outcomes at Austin Animal Center

## Project Overview

Every year, thousands of dogs enter animal shelters, but some find 
homes much faster than others. This project analyzes historical 
intake and outcome records from Austin Animal Center to identify 
factors associated with adoption outcomes and shelter stays.

Our objective is to identify dogs facing greater adoption challenges 
and provide data-driven recommendations for adoption outreach 
and shelter resource planning.

## Project Deliverables

- [Final Project Report](./B02-Finding-Forever-Homes.ipynb)
- [Interactive Tableau Dashboard](https://public.tableau.com/app/profile/alice.yen8584/viz/B02-Finding-Forever-Homes/Dashboard1)
- [Interactive Website — Finding Forever Homes](https://finding-forever-homes-team2.vercel.app)

## Business Problem

How can Austin Animal Center improve dog adoption outcomes, 
identify vulnerable dog populations, and allocate shelter 
resources more effectively?

## Dataset Sources

The datasets were obtained from the City of Austin Open Data Portal:

- [Austin Animal Center Intakes](https://data.austintexas.gov/d/wter-evkm)
- [Austin Animal Center Outcomes](https://data.austintexas.gov/d/9t4d-g238)

**Data period:** October 2013 – May 2025

| Metric | Count |
|---|---:|
| Original intake records | 173,812 |
| Original outcome records | 173,775 |
| Matched dog admissions | 93,741 |
| Unique dogs | 79,529 |

## Analytical Approach

- Data cleaning and preprocessing
- Chronological matching of intake and outcome records
- Exploratory data analysis using SQL
- Analysis of dog characteristics and intake circumstances
- Long-stay and repeat-admission analysis
- Interactive dashboard development
- Stakeholder-facing website development

## Key Findings

- **50.29%** of matched admissions resulted in direct adoption.
- The annual direct adoption rate increased from **42.61% in 2014 
  to 66.28% in 2024**.
- Only **4.83%** of matched stays exceeded 90 recorded days, yet 
  they accounted for **45.83%** of total recorded shelter days.
- Adoption rates declined with age, from **62.62% for puppies 
  to 27.17% for seniors**.
- Senior dogs and dogs entering with certain medical conditions 
  face greater adoption challenges.
- First-time and repeat admissions had similar adoption rates, 
  although repeat admissions experienced longer median 
  pre-adoption stays.

## Business Recommendations

1. Regularly review dogs with recorded stays exceeding 90 days.
2. Pilot targeted adoption outreach for senior dogs, dogs with 
   medical needs, and Pit Bull–type dogs.
3. Evaluate adoption, owner reunification, and repeat admissions 
   together to better understand shelter outcomes.
4. Improve foster placement records and admission histories.
5. Measure the effectiveness of outreach initiatives by comparing 
   outcomes among dogs with similar characteristics.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Google BigQuery | Data storage, cleaning, and analysis |
| SQL | Data transformation and analytical queries |
| Google Colab | Analysis and documentation |
| Tableau | Interactive dashboard and data visualization |
| Vercel | Website deployment |
| GitHub | Project documentation and repository hosting |

## Limitations

- The analysis is based on matched admissions at a single shelter.
- The findings demonstrate associations rather than causation.
- Recorded shelter stays may include time spent in foster care.
- Dogs with multiple admissions may appear more than once.
- Recorded characteristics may not always reflect a dog's 
  status at intake.

## Project Contributors

**Team B02**

- Ujjwala Kapoor — Project Manager
- Alice Yen
- Ruining Shan
- Yuxin Li

## Academic Information

**Boston University — Questrom School of Business**

- Program: MS in Business Analytics
- Course: BA777 — Business Analytics Toolbox
- Semester: Fall 2026

---

*Using data to help more dogs find their forever homes.*
