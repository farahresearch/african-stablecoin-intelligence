# African Stablecoin Intelligence

## Cross-Chain Stablecoin Activity, Liquidity, Wallet Concentration, and African Ecosystem Intelligence

![Project Status](https://img.shields.io/badge/Status-Research%20Complete-brightgreen)
![Python](https://img.shields.io/badge/Python-Data%20Analysis-blue)
![Blockchain](https://img.shields.io/badge/Focus-On--Chain%20Analytics-purple)
![Chains](https://img.shields.io/badge/Chains-Ethereum%20%7C%20Tron%20%7C%20Polygon-orange)

---

## Project Overview

African Stablecoin Intelligence is an on-chain research project examining stablecoin activity, liquidity distribution, transaction behavior, wallet concentration, cross-chain market structure, and the observable African crypto ecosystem.

The project analyzes stablecoin activity across Ethereum, Tron, and Polygon, with a particular focus on USDT, USDC, and DAI. The research combines blockchain data analysis, cross-chain comparison, wallet intelligence, liquidity concentration analysis, and African exchange attribution research.

The project was designed as a research and analytical framework for understanding how stablecoin liquidity moves across blockchain networks and how activity is distributed across tokens, chains, and wallets.

---

## Research Objectives

The project aims to:

- Measure stablecoin transaction activity and transferred value.
- Compare liquidity distribution across Ethereum, Tron, and Polygon.
- Compare stablecoin activity across USDT, USDC, and DAI.
- Identify the dominant chains by volume and transaction activity.
- Analyze wallet activity and identify high-volume and high-frequency wallets.
- Measure wallet-level liquidity concentration.
- Examine whether the stablecoin ecosystem is dominated by a small number of large wallets.
- Investigate candidate African exchange addresses and assess whether their activity can be directly attributed to the observed dataset.
- Develop a structured analytical dashboard and research output framework.

---

## Research Scope

### Blockchain Networks

- Ethereum
- Tron
- Polygon

### Stablecoins

- USDT
- USDC
- DAI

### African Ecosystem Coverage

Candidate entities investigated included:

- VALR — South Africa
- Luno — South Africa
- Remitano — Kenya
- Busha — Nigeria
- Quidax — Nigeria

The exchange attribution analysis is treated cautiously because publicly verifiable wallet attribution was not established for the candidate addresses within the analyzed dataset.

---

## Key Findings

### Overall Market

The analyzed dataset contains approximately:

- **$3.685 trillion** in observed stablecoin volume.
- **260.95 million** observed transactions.
- **470 active wallet entities** in the wallet-level analytical dataset.

These figures describe the observed dataset and should not be interpreted as a complete representation of the global stablecoin market.

### Stablecoin Structure

- **USDC** dominates the observed stablecoin market by volume.
- **USDC** also leads in transaction activity.
- **DAI** records the largest average transfer size among the analyzed stablecoins.

### Cross-Chain Liquidity

- **Ethereum** dominates observed stablecoin volume with approximately **80.64%** of volume.
- **Polygon** dominates transaction activity with approximately **65.17%** of transactions.
- Ethereum records the largest average transfer size at approximately **$187,591.76**.

This suggests a meaningful structural difference between transaction frequency and liquidity value: Polygon processes a larger number of transactions, while Ethereum carries the majority of observed value.

### Wallet Concentration

The wallet analysis shows a highly concentrated liquidity structure:

- Top 1% of wallets: **79.41%** of observed volume.
- Top 5% of wallets: **93.44%** of observed volume.
- Top 10% of wallets: **97.16%** of observed volume.

The results indicate that a very small number of wallets control the majority of observed stablecoin liquidity in the analytical dataset.

### African Ecosystem Attribution

Five candidate African exchange entities were investigated across South Africa, Kenya, and Nigeria.

- Verified exchange addresses observed: **0 of 5**.
- Direct entity attribution: **Not established**.
- Entities with confirmed activity: **0**.

Busha and Quidax addresses were identified on Bitcoin, which falls outside the primary three-chain scope of Ethereum, Tron, and Polygon.

Therefore, exchange-level activity should not be inferred without stronger public attribution evidence.

---

## Research Limitation

The primary limitation of this research is incomplete public exchange wallet attribution.

The analysis therefore prioritizes broader ecosystem-level observations rather than making unsupported claims about specific exchanges or entities.

This limitation is explicitly documented as part of the research rather than hidden, allowing future researchers to extend the analysis when better attribution data becomes available.

---

## Repository Structure

```text
african-stablecoin-intelligence/
│
├── README.md
├── methodology.md
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── final/
│
├── notebooks/
│   └── africa_stablecoin_analysis.ipynb
│
├── visualizations/
│   ├── overview/
│   ├── stablecoins/
│   ├── chains/
│   ├── wallets/
│   └── african_ecosystem/
│
├── insights/
│   ├── executive_summary.md
│   ├── research_findings.md
│   └── phase_findings/
│
├── queries/
└── dashboard/
```

---

## Dashboard

The project includes analytical dashboard outputs covering:

- Executive overview
- Stablecoin intelligence
- Cross-chain liquidity
- Wallet intelligence
- Wallet concentration
- African ecosystem intelligence

Dashboard visualizations are available in the `visualizations/` directory.

---

## Methodology

The research follows a multi-stage analytical workflow covering:

1. Data collection
2. Data audit and validation
3. Data cleaning and standardization
4. Master dataset construction
5. Stablecoin market analysis
6. Wallet intelligence
7. Wallet concentration analysis
8. Temporal and behavioral analysis
9. Entity attribution research
10. Cross-chain liquidity analysis
11. Visualization and dashboard development

Detailed methodology is documented in [`methodology.md`](methodology.md).

---

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- SQL
- Dune Analytics
- Blockchain explorers and public attribution sources

---

## Future Work

Future extensions of this research could include:

- Expanding the analysis to BNB Chain and additional networks.
- Adding Bitcoin stablecoin and wrapped asset coverage.
- Improving exchange and institutional wallet attribution.
- Integrating real-time blockchain data pipelines.
- Building an interactive Plotly Dash dashboard.
- Developing automated whale monitoring and alert systems.
- Expanding African country-level wallet attribution.
- Adding bridge and DEX flow analysis.
- Tracking stablecoin flows across African corridors.

---

## Research Disclaimer

This repository is an independent on-chain research project. All findings represent analysis of the available datasets and should be interpreted within the stated research scope and limitations.

Wallet addresses are not assumed to belong to specific entities unless attribution can be supported by reliable public evidence.

---

## Author

**Abdirahman Farah**

Independent On-Chain Data Analyst | Blockchain Intelligence Researcher

Focused on blockchain data analysis, stablecoin flows, wallet intelligence, cross-chain liquidity, and crypto market research.
