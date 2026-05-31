# energy-consumption-sql
# Worldwide Energy Consumption — SQL Data Analysis

An end-to-end SQL analysis of global energy use, production, emissions, GDP, and population covering roughly 230 countries. The goal was to move past simple "store and retrieve" SQL and actually answer real questions about how a country's economy, its energy appetite, and its emissions relate to one another.

The data comes from the U.S. Energy Information Administration (EIA), which tracks these indicators worldwide. Working with it meant the patterns I found reflect the real world — which made the analysis genuinely interesting to dig into.

## What this project does

Starting from six raw CSV files, I built a relational database in MySQL, loaded and cleaned the data, and then wrote a set of analytical queries to answer eighteen questions grouped into four themes:

- **Comparative analysis** — total emissions per country, top economies by GDP, production vs. consumption, and which fuels contribute most to emissions.
- **Trends over time** — how global emissions, GDP, population, and consumption have moved year to year.
- **Ratios & per-capita** — emission-to-GDP (carbon efficiency), energy use per person, and which economies are the most energy-hungry relative to their output.
- **Global comparisons** — the largest emitters' share of the world total, the most populous countries' emissions, and which countries have cut their per-person emissions the most.

## The data

Six tables, all linked to a central `country` table:

| Table | What it holds |
|---|---|
| `country` | Country names and IDs (the parent table) |
| `consumption` | Energy consumed, by country, fuel type, and year (quad Btu) |
| `production` | Energy produced, by country, fuel type, and year (quad Btu) |
| `emission_3` | CO2 emissions, by country, source, and year (million tonnes CO2) |
| `gdp_3` | GDP per country and year |
| `population` | Population per country and year (in thousands) |

Consumption, production, and emissions cover 2020–2023; GDP and population extend to 2024.

## Tools

- **MySQL 8** for the database and all queries
- **MySQL Workbench** for modelling and running the analysis (the ER model is included as a `.mwb` file)
- Data loaded using the Table Data Import Wizard and `LOAD DATA LOCAL INFILE`

## A few things worth highlighting

The part I'm most pleased with isn't the query count — it's the data problems I caught before they could quietly wreck the results:

- **The emissions table hides a total row.** Alongside the per-fuel rows (coal, gas, petroleum), each country has a `CO2 emissions` row that is already the sum of the others. Summing everything blindly double-counts every country's emissions. I verified this on the US (the three fuels add up exactly to the total row) and filtered accordingly — using the total row for totals, and excluding it when comparing fuels.

- **The supplied per-capita column was unusable.** The `per_capita_emission` field held the same constant value for every country and year, so I ignored it and derived per-capita figures myself from emissions and population.

- **A silent import bug zeroed out the data.** Several numeric columns were defined as integers, which rounded the small decimal values (most are well under 1) down to zero. Totals came out as 0 for nearly every country until I changed the columns to `DOUBLE` and reloaded — a good reminder to always sanity-check imported numbers.

A couple of findings that came out of it: the countries that reduced their per-person emissions the most from 2020 to 2023 were **Brunei, Luxembourg, Trinidad and Tobago, and the UAE** — interestingly, mostly small, energy-rich economies. And the emission-to-GDP ratio turned out to be a neat proxy for how energy-efficient an economy is, with resource- and industry-heavy economies sitting at the top.

## How to reproduce

1. Run the schema script to create the database and tables.
2. Import the CSVs from the `dataset` folder — **`country` first** (the others reference it via foreign keys), then the remaining five in any order.
3. Run the analysis queries.

## Demo

A full walkthrough of the project and queries:
**[Watch the demo video](https://drive.google.com/file/d/1NjV4cREtu-gR3BljU33hV6uKuShgl24B/view?usp=sharing)**

## Repository structure

```
energy-consumption-sql/
├── README.md
├── sql/              -- schema + analysis queries
├── dataset/          -- the six source CSV files
└── model/            -- MySQL Workbench ER model (.mwb)
```

## Author

**Suddapalli Viswanath** — built as a hands-on SQL data analysis project exploring the link between economic power, energy consumption, and emissions.


