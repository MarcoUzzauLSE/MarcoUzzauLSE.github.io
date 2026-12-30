# MarcoUzzauLSE.github.io

# Does producing more mean paying less?

**Mapping Sardinia's wholesale electricity market against Italy's**

Final project for PP434, *Automated Data Visualisation for Policymaking* (LSE), by Marco Uzzau.

- Live page: <https://marcouzzaulse.github.io/project.html>
- Repository: <https://github.com/MarcoUzzauLSE/MarcoUzzauLSE.github.io>

## What the project asks

Public debate about new power plants in Sardinia splits in two: some want them to serve Sardinians first and export only the rest, others want more plants whatever happens. The project tests one question with open data: does Sardinia make more electricity than it uses, and if so, does that show up in what it pays?

It looks at **wholesale** prices, not household bills. I wanted bills but found no usable data.

In short, using the data below:

- Sardinia's surplus (net production above consumption) rose from 5% of consumption in 2000 to 56% in 2025.
- Its yearly wholesale price went from above the national price (2005 to 2012) to below it (every year from 2021).
- Surplus and price gap are correlated (r = −0.72 over 2005 to 2025), but through a single step around 2013, so this is not proof of cause.

## Repository layout

| Path | What it holds |
|---|---|
| `project.html` | The project page (text, chart placeholders and the script that loads the charts) |
| `style.css` | Styles shared with the rest of the site |
| `project_charts/` | The seven Vega-Lite chart specifications (`.json`) |
| `project_data/` | The CSV files the charts read (see below) |

`index.html`, `portfolio.html` and `cv.pdf` belong to my general site and are not part of this project.

## Charts and their data

| Chart | Chart file | Data |
|---|---|---|
| 1. Production by source | `sardinia_electricity_production.json` | `sardinia_production_all_sources_combined.csv` |
| 2. Production by area | `sardinia_electricity_by_area.json` | same file, grouped with `province_lookup.csv` |
| 3. Sardinia balance map | `sardinia_balance_by_area.json` | `sardinia_balance_by_area.csv` |
| 4. Italy regional balance map | `regional_electricity.json` | `regional_balance.csv` |
| 5. Prices by zone | `it_electricity_prices_by_zone.json` | `it_electricity_prices_by_zone.csv` |
| 6. Overview (consumption, surplus, price gap) | `sardinia_overview.json` | Terna and GME data above |
| 7. Surplus against price gap | `correlation_surplus_prices.json` | `sardinia_balance_by_area.csv` and `it_electricity_prices_by_zone.csv` |

## Data sources

All data are open and were downloaded by hand from the original publishers.

| Data | Source | Years |
|---|---|---|
| Electricity production by province and source | [Terna, Download Center](https://dati.terna.it/en/download-center) (Generation, Statistics, Production, all sources) | 2000 to 2025 |
| Electricity consumption by province and sector | Terna, Download Center (Load, Statistics, Consumption by province and sector) | 2000 to 2025 |
| Production and demand by Italian region | Terna's yearbook tables, republished in the yearbooks of the Valle d'Aosta Region (public PDFs) | 2010 to 2023, except 2012 |
| Wholesale prices by market zone | [GME](https://www.mercatoelettrico.org), day-ahead market (MGP), yearly average zonal prices | 2005 to 2025 |
| Area boundaries for the Sardinia map | openpolis (Istat) | n/a |

Terna only lets you download one year at a time, so each year is a separate Excel file.

## How to reproduce it

### 1. Sardinia production and consumption (Terna)

1. In the Terna Download Center, download the yearly Excel files for Sardinia, one year at a time, 2000 to 2025: the production file (all sources, including both gross and net production) and the consumption file (by province and sector).
2. Open the notebook [Sardinia datasets from Terna Excel](https://colab.research.google.com/drive/1byawuPkzJV4mlq4ksADXcf3QXkThJB9n?usp=sharing) in Google Colab and run the cells.
3. When the file picker opens, select **all** the Excel files at once.
4. The notebook downloads `sardinia_datasets.zip`. Copy the CSV files inside into `project_data/`.

The notebook recognises each file by its columns, skips other files and exact duplicates, removes the "Applied filters" footer row, and stacks the years. It gives every row one of four fixed areas through `province_lookup.csv`, because Sardinia's provinces changed in 2006 and 2017. A province name missing from the lookup stops the notebook, so nothing is dropped silently.

Outputs:

| File | Content |
|---|---|
| `sardinia_production_all_sources_combined.csv` | All years, all sources, with the published province and the area |
| `sardinia_consumption_combined.csv` | The same for consumption, by sector |
| `sardinia_balance_by_area.csv` | Production, consumption and balance by year and area |
| `province_lookup.csv` | Which published province belongs to which of the four areas |

### 2. Italy regional map (Terna yearbook tables)

Open the notebook [Terna regional tables](https://colab.research.google.com/drive/1C2Xw-eDoo1R1GiglaN9KBziaY2nEXl0Z?usp=sharing) and run all cells. No files need to be uploaded.

The notebook loops over the yearbook editions (2025 back to 2011) on the Valle d'Aosta Region's website, where only the edition and the page number change in the address. It finds the page with the surplus and deficit table and reads each region's production and demand. Each edition shows data from two years earlier. It then checks every region's percentage against the one printed in the table, and the 20 regions against Italy's total. A region that fails a check is left as missing (NA) and the reason is written in the `check` column, so the rest of the year is kept. It saves `regional_balance.csv` (and a list of source addresses) as a zip.

Known gaps:

- **2012:** the yearbook table for that year was not found online.
- **Abruzzo, 2017 and 2018:** the row was not recognised (`row not found`).
- **2010:** the table has no Italy total row, so that year was not checked against it.

### 3. Prices (GME)

1. On the GME website, download the yearly average zonal prices of the day-ahead market (MGP) for 1 January 2005 to 31 December 2025. This gives one Excel file, `20050101_20251231_MGP_PrezziZonali.xlsx`.
2. Save it as a plain **CSV (comma delimited)**, not "CSV UTF-8". The UTF-8 version adds an invisible character at the start of the file that can break column names.
3. Save it as `project_data/it_electricity_prices_by_zone.csv`. No notebook is used. Column names are kept as in the GME file.

Calabria is left out of the charts because it became a separate zone only in 2021. From 2025 the national price is the PUN Index GME.

### 4. See the charts locally

The charts are loaded with `fetch`, so opening `project.html` directly from the folder will not work. Start a small web server in the repository folder and open the address it prints:

```
python -m http.server 8000
```

Then visit <http://localhost:8000/project.html>.

## Method notes

- **Surplus** = (net production ÷ consumption − 1) × 100, for each area and year. Net production excludes storage.
- **Gross and net:** the production charts (1 and 2) show gross production. The balance, the overview and the correlation use net production.
- **Four areas:** Cagliari (Cagliari, Carbonia-Iglesias, Medio Campidano, Sud Sardegna), Sassari (Sassari, Olbia-Tempio), Nuoro (Nuoro, Ogliastra) and Oristano. These are the four groups people in Sardinia commonly use, and they stay fixed across the changes in the legal provinces.
- **Consumption excludes network losses,** so the surplus in my charts is about 11 percentage points above the one in Terna's yearbook tables (used in the Italy map). The two are not directly comparable.
- **Renewables** in the Sardinia balance map means wind, solar and hydro, taken from the all-sources production file.
- **Price gap** = Sardinia's yearly average price minus Italy's, in EUR/MWh.
- **Correlation:** Pearson r between surplus and price gap over the 21 years 2005 to 2025.

## Why no price API

I tried API routes for prices and dropped them: the ones I found need registration and tokens, or limit use of the data. Downloading the file from GME needs neither, so anyone can replicate the project.

## Licence and reuse

The data belong to Terna, GME, the Valle d'Aosta Region (yearbook PDFs) and openpolis/Istat. Please check each publisher's terms before reusing them.