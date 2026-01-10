#  Hourly Electric Load Data - Data Dictionary

This data dictionary provides definitions for the datasets containing hourly electricity consumption (load) data for various regions within the scope of the PJM (Pennsylvania-Jersey-Maryland Interconnection) electric grid. These files are typically used for time series analysis and load forecasting projects.

## 1. Common Field Definitions (For All CSV/Parquet Files)

All datasets follow a consistent time-series format, including a timestamp and a column representing the hourly electricity load for a specific region in Megawatts (MW).

| Column Name | Data Type | Description | Requirement | Constraints/Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Datetime** | Timestamp (YYYY-MM-DD HH:MM:SS) | The exact timestamp corresponding to the recorded load. This field serves as the primary index for time-series operations. | Mandatory (Primary Key Candidate) | Hourly measurement frequency. |
| **[Region Name]\_MW** | Float (Decimal Number) | The **actual electricity consumption (Megawatts)** value for the specified region at the time recorded. | Mandatory | Values must be non-negative. |
| **[Region Name]** | Float (Decimal Number) | Load column convention used specifically in the consolidated files (`pjm_hourly_est.csv` and `est_hourly.paruqet`). Represents consumption in MW. | Mandatory | See the consolidated table below for specifics. |

## 2. Regional Datasets (Single Region Files)

These files provide granular hourly load data (MW) for individual utility companies or sub-regions within the PJM operational area.

| File Name | Covered Region | Example Column Name | Description |
| :--- | :--- | :--- | :--- |
| `AEP_hourly.csv` | AEP (American Electric Power) | `AEP_MW` | Hourly electric load for the AEP region. |
| `COMED_hourly.csv` | COMED (Commonwealth Edison) | `COMED_MW` | Hourly electric load for the COMED region. |
| `DAYTON_hourly.csv` | DAYTON (Dayton Power & Light) | `DAYTON_MW` | Hourly electric load for the DAYTON region. |
| `DEOK_hourly.csv` | DEOK (Duke Energy Ohio/Kentucky) | `DEOK_MW` | Hourly electric load for the DEOK region. |
| `DOM_hourly.csv` | DOM (Dominion Energy) | `DOM_MW` | Hourly electric load for the DOM region. |
| `DUQ_hourly.csv` | DUQ (Duquesne Light Company) | `DUQ_MW` | Hourly electric load for the DUQ region. |
| `EKPC_hourly.csv` | EKPC (East Kentucky Power Cooperative) | `EKPC_MW` | Hourly electric load for the EKPC region. |
| `FE_hourly.csv` | FE (FirstEnergy) | `FE_MW` | Hourly electric load for the FE region. |
| `NI_hourly.csv` | NI (Northern Illinois) | `NI_MW` | Hourly electric load for the NI region. |
| `PJME_hourly.csv` | PJM East | `PJME_MW` | Hourly electric load for the PJM East region. |
| `PJMW_hourly.csv` | PJM West | `PJMW_MW` | Hourly electric load for the PJM West region. |
| `PJM_Load_hourly.csv` | Total PJM Sum | `PJM_Load_MW` | The total hourly electric load for the entire PJM network. |

## 3. Consolidated Datasets (Combined Files)

These files merge data across multiple regions into a single schema for comprehensive analysis.

### 3.1. Common Schema for `pjm_hourly_est.csv` and `est_hourly.paruqet`

| Column Name | Data Type | Description | Requirement | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Datetime** | Timestamp | The exact timestamp of the record. | Mandatory | Time series index. |
| **AEP** | Float | Hourly load for the AEP region (MW). | Nullable | Missing data in earlier records should be handled during pre-processing. |
| **COMED** | Float | Hourly load for the COMED region (MW). | Nullable | Missing data in earlier records should be handled during pre-processing. |
| **DAYTON** | Float | Hourly load for the DAYTON region (MW). | Nullable | Missing data in earlier records should be handled during pre-processing. |
| **DEOK** | Float | Hourly load for the DEOK region (MW). | Nullable | Missing data in earlier records should be handled during pre-processing. |
| **DOM** | Float | Hourly load for the DOM region (MW). | Nullable | Missing data in earlier records should be handled during pre-processing. |
| **DUQ** | Float | Hourly load for the DUQ region (MW). | Nullable | Missing data in earlier records should be handled during pre-processing. |
| **EKPC** | Float | Hourly load for the EKPC region (MW). | Nullable | Missing data in earlier records should be handled during pre-processing. |
| **FE** | Float | Hourly load for the FE region (MW). | Nullable | Missing data in earlier records should be handled during pre-processing. |
| **NI** | Float | Hourly load for the NI region (MW). | Nullable | Missing data in earlier records should be handled during pre-processing. |
| **PJME** | Float | Hourly load for the PJM East region (MW). | Nullable | Missing data in earlier records should be handled during pre-processing. |
| **PJMW** | Float | Hourly load for the PJM West region (MW). | Nullable | Missing data in earlier records should be handled during pre-processing. |
| **PJM\_Load** | Float | The **Total** hourly electric load for the entire PJM network (MW). | Mandatory | This column provides the aggregated system load. |

## 4. Pre-processing and Contextual Notes

These datasets are ideal for Energy Load Forecasting models. Feature engineering from the `Datetime` column (e.g., extracting hour, day of week, month, year, holidays) is highly recommended.

* **PJM (Pennsylvania-Jersey-Maryland Interconnection):** PJM is a regional transmission organization (RTO) that coordinates the movement of wholesale electricity in all or parts of 13 states and the District of Columbia.
* **Data Quality:** Users should be prepared to handle **Null** or **NaN** values, particularly in the early years of the consolidated files, by implementing an appropriate imputation or data cleansing strategy.
