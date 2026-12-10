# Internet Access Growth in Sub-Saharan Africa (2005 to 2024)

**Question:** Which African countries have grown fastest in internet access since 2005, and how does Kenya compare?

This project uses World Bank open data to compare the change in internet use across 45 Sub-Saharan African countries, with a closer look at Kenya and its neighbours.

## Key findings

- **South Africa (+70.9 points), Ghana (+70.3) and Cabo Verde (+68.7)** grew fastest, each starting 2005 below 8% and reaching 72% to 78% by 2024.
- **Kenya rose from 3.1% to 35.0% (+31.9 points)**, ranking 26th of 45 and sitting below the regional median gain of 36.3 points.
- **Kenya, Rwanda (+31.1) and Tanzania (+30.1)** grew at a similar pace. Ethiopia gained 21.7 points and Uganda 7.2, ranking last.
- In Kenya, **mobile subscriptions passed 100 per 100 people in 2019** and reached 126.5 in 2024, while internet use reached 35.0%.

![Top growth chart](images/top_growth.png)

![Kenya over time](images/kenya_over_time.png)

The full analysis, with code and notes, is in [`analysis.ipynb`](analysis.ipynb).

## Data

World Bank Open Data (data.worldbank.org), downloaded as CSV:

- Individuals using the Internet (% of population)
- Mobile cellular subscriptions (per 100 people)
- GDP per capita (current US$)

The original files are in `data/raw`, and the cleaned, merged table is in `data/clean`.

## Method

- Countries come from the World Bank's **Sub-Saharan Africa** region. North African countries are not included, because the World Bank groups them with the Middle East.
- Growth is measured as the change in **percentage points** between 2005 and 2024, for countries with data in both years.

## Limitations

- Percentage-point gains depend partly on a country's starting level.
- Internet-use figures come from national surveys and estimates. Uganda's 2024 value is unusually low and should be checked against other sources.
- Mobile subscriptions above 100 per 100 people usually reflect multiple SIM cards per person.

## How to run

1. Create a virtual environment: `python -m venv .venv`
2. Activate it: `.venv\Scripts\activate`
3. Install packages: `pip install -r requirements.txt`
4. Open `analysis.ipynb`, select the `.venv` kernel, and run all cells.

## Author

Evalyne Kamuri, Data Analyst, Nairobi, Kenya