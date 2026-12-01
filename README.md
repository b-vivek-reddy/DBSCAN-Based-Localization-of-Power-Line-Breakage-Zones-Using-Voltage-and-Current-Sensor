# DBSCAN-Based-Localization-of-Power-Line-Breakage-Zones-Using-Voltage-and-Current-Sensor
DBSCAN-Based Localization of Power Line Breakage Zones is an unsupervised machine learning system that identifies and pinpoints damaged grid sections by clustering spatial and electrical anomalies from voltage and current sensors.

An unsupervised machine learning pipeline and interactive Streamlit dashboard that localizes likely power line breakage zones on distribution feeders using low-rate voltage and current sensor streams.

## Overview

Broken or fallen conductors on distribution feeders are typically located only after customer outage reports or manual line patrols, even though distributed sensors already record sudden voltage and current drops near the fault. Because labelled fault records are scarce and single-sensor glitches are common, this project uses a completely **label-free, unsupervised workflow**:

1. **Streaming-Ready Baseline:** Computes a past-only rolling median over the previous 12 samples (60 minutes) per sensor.
2. **Anomaly Flagging:** Flags readings where relative voltage deviation Δ V ≥ 12% or current deviation Δ I ≥ 25%.
3. **Spatial-Temporal Clustering:** Groups flagged readings per feeder and 5-minute time window using **DBSCAN** with a Haversine distance metric (ε = 0.35 km, MinPts = 2), rejecting isolated sensor glitches as noise (`-1`).
4. **Incident Zone Merging:** Merges consecutive window-level clusters on the same feeder (within 60 min and 0.35 km) into incident-level breakage zones and computes their geographic centroids.
5. **Post-Hoc Validation:** Evaluates predicted zones against maintenance-crew fault reports using a greedy one-to-one matching rule (≤ 0.5 km spatial tolerance, ≤ 60 min temporal tolerance).

---

## Repository Structure

```text
Power_Line_Fault_Localization/
├── .streamlit/
│   └── config.toml                # Streamlit UI configuration
├── data/
│   ├── sensor_data.csv            # Synthetic sensor readings (20,736 rows, 36 sensors, 3 feeders)
│   └── maintenance_reports.csv    # Ground-truth validation reports (used post-clustering only)
├── frontend/
│   ├── charts.py                  # Time-series, deviation scatter, and benchmark visualizations
│   ├── maps.py                    # Geospatial maps of feeders, sensors, centroids, and reports
│   ├── style.css                  # Custom dashboard styling
│   └── theme.py                   # Color palette and layout constants
├── outputs/
│   ├── anomalies.csv              # Flagged sensor anomalies exceeding ΔV / ΔI thresholds
│   ├── clustered_anomalies.csv    # Anomalies annotated with DBSCAN cluster labels
│   ├── predicted_fault_zones.csv  # Merged incident-level fault zone centroids and summaries
│   ├── validation_matches.csv     # One-to-one matches between predicted zones and crew reports
│   ├── metrics.json               # Precision, Recall, F1-score, and mean localization error
│   └── run_summary.json           # Execution metadata and parameter snapshot
├── src/
│   └── pipeline.py                # Core preprocessing, anomaly detection, DBSCAN, and validation logic
├── app.py                         # Interactive Streamlit web dashboard
├── run_project.py                 # CLI entry point to execute the end-to-end pipeline
└── requirements.txt               # Python dependencies
```

---

## Getting Started

### Prerequisites
* Python 3.9+
* `pip` package manager

### Installation

1. **Clone or extract the repository:**
   ```bash
   cd Power_Line_Fault_Localization
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

---

## Usage

### 1. Run the Pipeline via CLI
Execute the standalone pipeline script to process `data/sensor_data.csv` and generate all CSV and JSON artifacts inside `outputs/`:
```bash
python run_project.py
```

### 2. Launch the Interactive Dashboard
Start the Streamlit application to interactively tune thresholds ($\tau_V, \tau_I$), DBSCAN parameters ($\varepsilon$, $\text{MinPts}$), and matching tolerances, inspect geospatial maps, or upload custom sensor/report CSVs:
```bash
streamlit run app.py
```

---

## Data Schemas

The pipeline and dashboard accept custom datasets adhering to the following schemas:

### `sensor_data.csv`

| Column | Description |
| :--- | :--- |
| `Timestamp` | ISO timestamp of the reading (e.g., `2026-10-01 05:00:00`) |
| `Feeder_ID` | Distribution feeder identifier (e.g., `F01`, `F02`, `F03`) |
| `Sensor_ID` | Unique sensor identifier (e.g., `F01_S05`) |
| `Voltage` | Measured phase/line voltage in Volts (`V`) |
| `Current` | Measured line current in Amperes (`A`) |
| `Latitude` | Sensor geographic latitude (decimal degrees) |
| `Longitude` | Sensor geographic longitude (decimal degrees) |

### `maintenance_reports.csv` *(Validation Only)*

| Column | Description |
| :--- | :--- |
| `Report_ID` | Unique maintenance report identifier (e.g., `R001`) |
| `Reported_Timestamp` | Timestamp when the fault was logged by crews |
| `Feeder_ID` | Affected feeder identifier |
| `Actual_Latitude` | Verified fault latitude |
| `Actual_Longitude` | Verified fault longitude |
| `Fault_Type` | Fault category description |

---

## Default Pipeline Parameters

| Stage | Parameter | Default Value | Description |
| :--- | :--- | :--- | :--- |
| **Baseline** | Rolling Window | `12` samples (`60 min`) | Past-only rolling median (minimum `3` samples required) |
| **Anomaly** | Voltage Threshold ($\tau_V$) | `0.12` (`12%`) | Relative voltage deviation cutoff |
| **Anomaly** | Current Threshold ($\tau_I$) | `0.25` (`25%`) | Relative current deviation cutoff |
| **Clustering** | $\varepsilon$ (Haversine) | `0.35 km` | Maximum great-circle distance between neighbor anomalies |
| **Clustering** | $\text{MinPts}$ | `2` | Minimum flagged sensors in a 5-min window to form a cluster |
| **Merging** | Time / Radius Gap | `60 min` / `0.35 km` | Thresholds to merge window clusters into one incident zone |
| **Validation** | Match Radius / Time | `0.50 km` / `60 min` | Tolerances for one-to-one matching against crew reports |

---

## Experimental Summary (Synthetic Dataset)

* **Dataset Scale:** 20,736 records across 36 sensors (12 per feeder on `F01`–`F03` at ~0.12 km spacing) sampled every 5 minutes over 48 hours, containing 3 simulated line breaks.
* **Clean Detection:** 117 anomalous readings were flagged and grouped into 39 window-level clusters, merging cleanly into **3 incident zones** that matched all **3 maintenance reports** (`Precision = 1.00`, `Recall = 1.00`, `F1 = 1.00`, mean centroid error = `2.5 cm`).
* **Noise Robustness:** When `0.5%` of readings were corrupted with random isolated voltage dips (20–40%), DBSCAN maintained an **F1-score of `0.89`** ($\text{MinPts}=2$) and **`1.00`** ($\text{MinPts}=3$), whereas K-means, single-link agglomerative clustering, and threshold-only baselines dropped to **`0.06`**.

---

## Limitations & Future Work

* **Synthetic Data:** Validation metrics confirm end-to-end pipeline consistency on simulated faults rather than field accuracy; evaluation on operational utility telemetry is the primary next step.
* **Spatial vs. Topological Distance:** Haversine distance measures straight-line proximity; incorporating feeder graph topology will prevent grouping electrically disconnected branches that are geographically close.
* **Dynamic Baselines:** Incorporating time-of-day, seasonal load profiles, and breaker status will help reduce false flags during routine switching events.

---

## Author

* **Bujunuri Vivek** — School of Computer Science & Engineering, Lovely Professional University, Phagwara, Punjab, India
