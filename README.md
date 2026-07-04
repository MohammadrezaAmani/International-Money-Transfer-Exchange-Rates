<div align="center">

# 💳 International Money Transfer Exchange Rates
### Remittance Corridors, SWIFT Margins & Fintech Pricing Disruption Models

[![Kaggle](https://img.shields.io/badge/Platform-Kaggle-blue?logo=kaggle)]()
[![Files](https://img.shields.io/badge/Files-20_Corridors-1abc9c)]()
[![Domain](https://img.shields.io/badge/Domain-Remittance_Economics-16a085)]()
![Date](https://img.shields.io/badge/date-2026--07--04-blue)

*Quantifying the hidden friction costs of global remittances, SWIFT transfers, and cross-border capital flows.*

</div>

## 📖 1. Executive Summary & Market Context
When capital moves across borders—whether via institutional SWIFT networks, HAWALA systems, or specialized money transfer operators (MTOs) like Western Union—it is subjected to "Transfer Rates." These rates are structurally distinct from both interbank rates and retail bank rates. They embed complex margins covering wire fees, AML/KYC compliance costs, counterparty risk in unbanked regions, and liquidity lock-up periods.

This dataset tracks these specific transfer rates across 20 critical global remittance corridors. It provides an invaluable foundation for Fintech startups building pricing algorithms to undercut traditional banks, for international labor economists studying migration wealth flows, and for quant developers building cross-border arbitrage routing systems.

---

## 🗂️ 2. Dataset Architecture & Exhaustive File Inventory

The `transfer/` directory contains 20 JSON files (`transfer_[CURRENCY].json`). These specifically target corridors with high volumes of migrant labor, institutional trade, or offshore capital flows.

### A. Primary Global Reserve Currencies
The most liquid transfer corridors, usually featuring the tightest margins over interbank rates.
*   `transfer_usd.json`, `transfer_usd2.json` (Potential variation in transfer method/SWIFT vs. direct)
*   `transfer_eur.json`, `transfer_eur2.json`
*   `transfer_gbp.json`

### B. High-Volume Labor Migration Corridors
These corridors are where the highest friction costs are typically extracted from migrant workers.
*   **South Asia:** `transfer_inr.json` (India - massive expat remittance corridor), `transfer_pkr.json` (Pakistan), `transfer_bdt.json` (Bangladesh), `transfer_npr.json` (Nepal), `transfer_lkr.json` (Sri Lanka), `transfer_mmr.json` (Myanmar).
*   **Southeast Asia:** `transfer_myr.json` (Malaysia), `transfer_philippines.json` (Philippines).

### C. Regional Trade & Energy Corridors
*   **Middle East & CIS:** `transfer_aed.json` (UAE Dirham - regional trade hub), `transfer_sar.json` (Saudi Riyal), `transfer_qar.json` (Qatar), `transfer_kwd.json` (Kuwait), `transfer_omr.json` (Oman).
*   **Emerging Europe/Asia:** `transfer_try.json`, `transfer_try2.json` (Turkey - high inflation transfer dynamics), `transfer_rub.json` (Russia - sanctioned transfer mechanics), `transfer_cny.json` (China).

---

## 🧬 3. Deep Data Schema & Ingestion Logic

Because transfer rates are often quoted as a single "consumer rate" rather than a strict bid-ask spread, the analysis focuses on the deviation of this rate from the baseline interbank rate.

### 🛠️ Advanced Python Ingestion & Friction Cost Calculator
```python
import json
import pandas as pd
import re

class TransferRateIngestor:
    @staticmethod
    def load_transfer_data(filepath: str) -> pd.DataFrame:
        with open(filepath, 'r', encoding='utf-8') as f:
            raw = json.load(f)
            
        df = pd.DataFrame(raw['data'], columns=[
            'Open', 'Low', 'High', 'Close', 'Abs_Change', 'Pct_Change', 'Gregorian_Date', 'Jalali_Date'
        ])
        
        for col in ['Open', 'Low', 'High', 'Close', 'Abs_Change']:
            df[col] = pd.to_numeric(df[col].astype(str).str.replace(',', '', regex=False), errors='coerce')
            
        df['Pct_Change'] = pd.to_numeric(
            df['Pct_Change'].astype(str).str.replace(r'<[^>]+>', '', regex=True).str.replace('%', ''),
            errors='coerce'
        )
        df['Gregorian_Date'] = pd.to_datetime(df['Gregorian_Date'])
        return df.set_index('Gregorian_Date')

    @staticmethod
    def calculate_friction_cost(transfer_df: pd.DataFrame, interbank_df: pd.DataFrame) -> pd.DataFrame:
        """
        Calculates the hidden 'Tax' on cross-border transfers.
        Requires passing the corresponding free-market interbank dataframe.
        """
        merged = transfer_df.join(interbank_df, lsuffix='_Transfer', rsuffix='_Interbank')
        # Positive friction cost means the consumer loses money compared to interbank
        merged['Hidden_Friction_Abs'] = merged['Close_Transfer'] - merged['Close_Interbank']
        merged['Hidden_Friction_Pct'] = (merged['Hidden_Friction_Abs'] / merged['Close_Interbank']) * 100
        return merged

# Example: Calculate friction cost for Indian Rupee remittances
# transfer_inr = TransferRateIngestor.load_transfer_data('transfer/transfer_inr.json')
# free_inr = ForexDataIngestor.load_fx_data('currency/price_inr.json') # Assuming Forex loader exists
# friction_df = TransferRateIngestor.calculate_friction_cost(transfer_inr, free_inr)
```

---

## 🔬 4. Advanced Quantitative & Scientific Applications

### A. Remittance Cost Elasticity Modeling
Merge this dataset with macroeconomic migration data (e.g., World Bank bilateral migration matrices). You can build econometric models to calculate the **Price Elasticity of Remittances**—quantifying exactly how sensitive the volume of money sent home by migrant workers is to a 1% increase in the transfer rate friction cost.

### B. Fintech Pricing Strategy & Market Entry
Use Machine Learning (e.g., K-Means Clustering) on the `Hidden_Friction_Pct` timeseries across the 20 corridors. This will algorithmically identify which corridors are currently being "overcharged" by traditional MTOs, providing a data-driven roadmap for Fintech companies to launch targeted marketing campaigns and capture market share.

### C. Arbitrage Routing Algorithms (Capital Flight)
For large institutional capital movers, transferring money via direct SWIFT might be more expensive than routing it through a third country. By comparing `transfer_aed.json`, `transfer_usd.json`, and `transfer_inr.json` simultaneously, you can build graph-based shortest-path algorithms (like Dijkstra's) to find the cheapest mathematical route to move capital from point A to point B.

---

## 📚 5. Rigorous Academic Citation

**BibTeX Format:**
```bibtex
@misc{amani_2024_transfer,
  author       = {Mohammadreza Amani},
  title        = {International Money Transfer Exchange Rates},
  year         = {2024},
  publisher    = {Kaggle},
  url          = {https://www.kaggle.com/datasets/mohammadrezaamani/international-money-transfer-exchange-rates},
  note         = {Features 20 critical remittance corridors and SWIFT transfer margins.}
}
```
**APA Format:**
> Amani, M. (2024). *International Money Transfer Exchange Rates* [Data set]. Kaggle. https://www.kaggle.com/datasets/mohammadrezaamani/international-money-transfer-exchange-rates

**MLA Format:**
> Amani, Mohammadreza. "International Money Transfer Exchange Rates." *Kaggle*, 2024, www.kaggle.com/datasets/mohammadrezaamani/international-money-transfer-exchange-rates.

---

## 👤 6. Author & Contact
**Mohammadreza Amani**  
🔗 [GitHub Profile](https://github.com/MohammadrezaAmani)  
✉️ [more.amani@yahoo.com](mailto:more.amani@yahoo.com)

---
<div align="center">

**⚖️ Disclaimer:** *This dataset is provided for educational, research, and algorithmic backtesting purposes only. While every effort has been made to ensure data quality and consistency, no guarantee is made regarding its completeness or accuracy. This dataset does not constitute financial, investment, or trading advice.*

<br>

**🙏 Acknowledgements:** *The documentation for this project was prepared with the assistance of **Zhipu AI - GLM-4.7**. AI was used to improve the writing, structure, and readability of the documentation, while the dataset, data collection, processing, validation, and maintenance were carried out by the author.*

<br>

*If this dataset saves you hours of data collection or proves useful in your research or projects, please consider giving it an ⭐ on GitHub and an ⬆️ **Upvote** on Kaggle. Your support helps keep the dataset actively maintained and regularly updated.*

</div>
