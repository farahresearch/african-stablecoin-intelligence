# Data Collection Queries

## Overview

This directory documents the SQL-based data collection strategy used for the African Stablecoin Intelligence project.

The project collected blockchain activity data through Dune Analytics and subsequently processed, standardized, and analyzed the resulting datasets using Python and pandas.

## Data Collection Scope

The research focused on stablecoin activity across three blockchain networks:

- Ethereum
- Polygon
- Tron

The primary analytical period was March 2026.

## Stablecoins

The analysis focused on the following stablecoins:

- USDT
- USDC
- DAI

## Query Documentation Status

The original Dune SQL queries used during the initial data collection stage are not currently available in the local project files.

Rather than reconstructing historical SQL queries without verification, this repository documents the data collection methodology and preserves the resulting datasets used in the analysis.

The processed and final datasets are available in the data/ directory.

## Data Collection Workflow

The general workflow was:

1. Identify relevant stablecoin contracts and blockchain networks.
2. Query blockchain activity using Dune Analytics.
3. Extract hourly transaction and wallet-level summaries.
4. Collect wallet hub and activity data.
5. Export or manually record the resulting datasets.
6. Standardize datasets across Ethereum, Polygon, and Tron.
7. Construct master hourly and wallet datasets.
8. Perform cross-chain and stablecoin comparisons.
9. Conduct wallet concentration and liquidity analysis.
10. Produce research findings and visualizations.

## Data Processing

After collection, the datasets were processed using Python and pandas.

Key processing activities included:

- Data cleaning
- Schema standardization
- Duplicate checking
- Dataset merging
- Token normalization
- Chain normalization
- Wallet-level aggregation
- Transaction volume calculation
- Transaction count calculation
- Unique sender and receiver analysis
- Wallet concentration analysis
- Cross-chain comparison

## Reproducibility Note

Because the original Dune SQL queries are not preserved in the current project archive, exact query-level replication of the initial data extraction is not currently possible.

However, the repository preserves the resulting raw, processed, and final datasets, together with the master analysis notebook and methodology documentation.

Future versions of the project should preserve all SQL queries used for data extraction in this directory.

## Recommended Future Structure

Future query files may follow this structure:

queries/
├── README.md
├── ethereum/
├── polygon/
├── tron/
├── stablecoins/
└── wallet_analysis/

Each SQL query should document:

- Data source
- Blockchain
- Token
- Date range
- Purpose
- Tables used
- Query logic
- Output dataset

## Research Integrity

The absence of the original SQL queries is explicitly documented to maintain transparency and avoid presenting reconstructed queries as the original research queries.

The datasets used for analysis remain available in the repository for inspection and further research.