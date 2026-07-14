# Projeto Integrador Técnico em IA — Public Servant Salary Analysis & Prediction

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-4-5B4638?logo=Python&logoColor=white)

Academic project (Integrador for **Técnico em IA at IFNMG**) that imports public servant data from the transparency API of **Governador Valadares (MG, Brazil)** to analyze and predict salaries using statistics and Machine Learning.

## Features

- **API Client** — queries `dadosabertos-portalfacil.azurewebsites.net` across 8 data categories
- **Paginated Data Retrieval** — automatically paginates through all API pages to build DataFrames
- **Data Categories:**
  - Organizational (Units, Electronic Diaries, Service Guides)
  - Contracts, Partnerships, Bidding
  - Budgetary (Expenses, Revenue, Commitments, Payments)
  - COVID-19 (Epidemiological bulletins, expenses)
  - Human Resources (Servidores/payroll)
  - Legislation & Public Accounts
  - Public Works
  - Legislative Processes
- **Job Title Normalization** — regex-based cleaning pipeline (`transmutar_lista_cargos`):
  - Extracts work hours (40H, 12X36)
  - Removes rank suffixes (Roman numerals, numbers)
  - Removes parenthetical details and class/year identifiers
- **Data Export/Import** — saves to CSV via Google Drive, loads from GitHub raw
- **ML Goal** — predict net salary (`vlLiquido`) based on role, department, and employee name using scikit-learn

## Tech Stack

Python, Jupyter Notebook/Google Colab, Pandas, Requests, BeautifulSoup, re, scikit-learn, Google Drive API

## Dataset Columns

| Column | Description |
|--------|-------------|
| `numMatricula` | Registration number |
| `descServidor` | Employee name |
| `descUnidade` | Department/unit |
| `descCargo` | Job title |
| `descFuncao` | Function/role |
| `descVinculo` | Contract type |
| `vlBase` | Base salary |
| `vlProvento` | Total earnings |
| `vlDesconto` | Deductions |
| `vlLiquido` | **Net salary (target)** |

## Architecture

Single Jupyter Notebook with cells for:
1. Problem statement & introduction
2. API client functions (`categorias`, `busca_dados`, `make_df`)
3. Data cleaning (`transmutar_lista_cargos` regex)
4. API data collection with pagination
5. Google Drive export
6. CSV import (GitHub raw)
7. Data exploration & analysis
8. ML preprocessing (scikit-learn)

## Usage

Open `Projeto_Integrador.ipynb` in Google Colab and run all cells.
