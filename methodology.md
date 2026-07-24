# Methodology

## 1. Research Objective

African Stablecoin Intelligence investigates stablecoin activity across Ethereum, Tron, and Polygon, with a focus on liquidity distribution, transaction activity, wallet concentration, stablecoin market structure, and the observable African crypto ecosystem.

The research aims to understand how stablecoin liquidity is distributed across networks and assets, how transaction activity differs between chains, and how concentrated stablecoin flows are among observed wallets.

---

## 2. Research Scope

The analysis covers three blockchain networks:

- Ethereum
- Tron
- Polygon

The stablecoins examined include:

- USDT
- USDC
- DAI

The primary analysis period is March 2026.

The research also investigates candidate African crypto exchanges and entities associated with:

- Kenya
- Nigeria
- South Africa

---

## 3. Data Collection

The project used blockchain activity data collected from Dune Analytics and organized into chain-level and wallet-level datasets.

The initial datasets included:

- Hourly Ethereum stablecoin flow summaries
- Ethereum wallet hub data
- Hourly Polygon stablecoin summaries
- Polygon wallet hub data
- Hourly Tron stablecoin summaries
- Tron wallet hub data

The collected data was subsequently organized into raw, processed, and final research datasets.

---

## 4. Data Audit and Validation

Before analysis, datasets were reviewed for:

- Missing values
- Duplicate observations
- Inconsistent column structures
- Chain naming inconsistencies
- Token naming inconsistencies
- Data type issues
- Wallet address formatting
- Unexpected records

Validation checks were applied throughout the research workflow to ensure that datasets used in later phases were internally consistent.

---

## 5. Data Cleaning and Standardization

The datasets were standardized to create consistent analytical structures across Ethereum, Tron, and Polygon.

Cleaning activities included:

- Standardizing column names
- Converting numeric fields into appropriate data types
- Standardizing chain identifiers
- Standardizing token identifiers
- Handling duplicate observations
- Organizing wallet-level records
- Preparing datasets for cross-chain comparison

---

## 6. Master Dataset Construction

The cleaned datasets were consolidated into master analytical datasets.

The main master datasets include:

- `master_hourly.csv`
- `master_wallets.csv`

These datasets provided the foundation for subsequent analysis of:

- Transaction activity
- Stablecoin volume
- Wallet activity
- Chain-level liquidity
- Token-level market structure
- Wallet concentration
- Cross-chain liquidity

---

## 7. Stablecoin Market Analysis

The project compared USDT, USDC, and DAI using:

- Total transaction counts
- Total transaction volume
- Transaction market share
- Volume market share
- Average transfer size

This analysis was used to identify dominant stablecoins and differences in transaction behavior across assets.

---

## 8. Cross-Chain Liquidity Analysis

Ethereum, Tron, and Polygon were compared using:

- Total stablecoin volume
- Total transaction count
- Volume share
- Transaction share
- Unique senders
- Unique receivers
- Average transfer size

The analysis examined which networks dominate stablecoin liquidity and which networks process the highest transaction activity.

---

## 9. Wallet Intelligence and Concentration Analysis

Wallet-level analysis was conducted to identify:

- Top wallets by transaction volume
- Top wallets by transaction count
- Wallet activity distribution
- Wallet concentration
- Pareto distribution of liquidity

Concentration metrics were calculated for the top 1%, 5%, and 10% of observed wallets.

The analysis was designed to identify whether stablecoin liquidity is broadly distributed or concentrated among a relatively small number of wallets.

---

## 10. African Ecosystem Analysis

The project investigated candidate exchange entities associated with Kenya, Nigeria, and South Africa.

The entities examined included:

- VALR
- Luno
- Remitano
- Busha
- Quidax

Candidate wallet addresses were compared against the available master datasets.

No direct exchange-level attribution was established from the available public wallet data.

Therefore, the research does not claim that observed blockchain activity belongs to specific exchanges without sufficient evidence.

---

## 11. Visualization and Dashboard Development

The project developed visualizations covering:

- Executive overview
- Stablecoin market structure
- Cross-chain liquidity
- Transaction activity
- Wallet intelligence
- Wallet concentration
- Pareto analysis
- African ecosystem coverage
- Exchange attribution status

Visualizations were created using Python-based analytical tools and organized into thematic dashboard sections.

---

## 12. Research Limitations

The primary limitation is incomplete public attribution of exchange-controlled blockchain addresses.

In addition:

- Some candidate African exchange addresses were not observed in the analyzed datasets.
- Busha and Quidax candidate addresses were associated with Bitcoin, which was outside the primary three-chain analytical scope.
- Wallet addresses cannot reliably be assigned to exchanges or countries without sufficient attribution evidence.
- The observed dataset should therefore be interpreted as an analysis of the selected blockchain ecosystem rather than a complete measurement of all African stablecoin activity.

---

## 13. Research Integrity

The project distinguishes between:

- Observed blockchain activity
- Verified entity attribution
- Candidate entities
- Research interpretation

Where attribution could not be verified, the analysis explicitly reports the limitation rather than inferring ownership from unsupported assumptions.

This approach is intended to maintain analytical transparency and reproducibility.

---

## 14. Reproducibility

The repository is organized to separate:

- Raw data
- Processed data
- Final research outputs
- Notebooks
- Visualizations
- Research insights
- Dashboard assets

The project is designed so that future researchers can inspect the analytical workflow, review the datasets, reproduce the analysis where possible, and extend the research with additional chains, exchange attribution data, and longer observation periods.
