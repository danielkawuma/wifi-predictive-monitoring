# Predictive WiFi Monitoring for Alert Fatigue Reduction

**Incident consolidation and risk prioritisation for WiFi access points**

Daniel Kawuma and Orla Nerys Asiimwe · MSC 7103 Machine Learning, Makerere University, 2026

## The problem

Most WiFi monitoring tools send an alert every time a reading crosses a threshold. When an access point (AP) stays congested for an hour, the administrator receives the same alert again and again, and eventually starts ignoring them. This is alert fatigue.

This project sends fewer but more useful notifications. For each AP it:

1. **forecasts** how busy the AP will be over the next few minutes,
2. **decides a risk level** (normal, warning or high) from the forecast and the AP's own thresholds,
3. **consolidates** repeated and related alerts into one incident, and
4. **prioritises** incidents so the most serious ones come first.

## Results on the test period (unseen days)

| | WiSe: channel busyness | WiSe: struggling users | WiFi AP logs: users and download |
|---|---|---|---|
| Conventional notifications | 15,542 | 16,676 | 25,834 |
| Consolidated notifications | 791 | 358 | 2,590 |
| Reduction | 94.9% | 97.9% | 90.0% |
| Problem periods caught | 98.3% | 100% | 89.8% |
| High-risk periods ranked High | 100% | 100% | 100% |
| Risk-level macro F1, forecast against persistence | 0.707 against 0.694 | 0.775 against 0.735 | 0.669 against 0.641 |

**Forecasters chosen on the validation period:**
- **WiSe busyness:** LSTM, test MAE 2.87 percentage points against 3.26 for the baseline.
- **WiFi AP logs:** gradient boosting, 1.03 users against 1.07, and 1.89 Mbps against 2.07.

The full comparison (Ridge, gradient boosting, LSTM, Chronos-2 as-is and fine-tuned) is in the notebook and in `reports/`.

## Repository contents

```
WiFi_Predictive_Monitoring.ipynb   the full project, with outputs
requirements.txt                   Python packages
data/operational/                  cleaned WiFi AP observations and their description
reports/                           result tables (CSV), settings (JSON) and figures (PNG)
CITATION.cff                       how to cite this work
LICENSE                            MIT licence (code)
```

## Data

**WiSe** (public). Residential WiFi measurements from 30 home APs in Madison, Wisconsin, March 2013 (Patro, Govindan and Banerjee, *Observing Home Wireless Experience through WiFi APs*, MobiCom 2013). It isn't redistributed here. Download the data release from the authors' page, <https://pages.cs.wisc.edu/~patro/wise_datarelease/index.html>, and save the archive in the project folder as `wise_data_release.tar.gz`.

**WiFi AP logs** (shared with permission). Operational reports from 224 public WiFi APs, 21 October to 11 December 2023, provided by the network operator. The original archive isn't included. The cleaned file the notebook builds from it is in `data/operational/wifi_ap_observations.parquet`; see `data/operational/README.md`. The logs contain no personal information.

## How to run

The notebook was developed on **Google Colab with a T4 GPU**. It also runs in local Jupyter, but cells M03 and M05 are much slower without a GPU, and M05 needs one.

1. Copy this repository into a folder on your Google Drive (or your computer).
2. Add the WiSe archive to the same folder as `wise_data_release.tar.gz`.
3. Open `WiFi_Predictive_Monitoring.ipynb` in Colab and choose **Runtime > Change runtime type > T4 GPU**.
4. In cell **S00**, set `COLAB_PROJECT_DIR` to that Drive folder. Locally, the notebook's own folder is used automatically.
5. Run the cells from top to bottom.

Everything else is created by the notebook: `data/` for prepared data, `reports/` for results and `models/` for trained models. The first run takes roughly 30–45 minutes; later runs skip the preparation steps. Chronos-2 (about 480 MB) is downloaded from Hugging Face by cell M04, and M05 recreates the fine-tuned version.

## Notebook structure

| Section | Cells | What happens |
|---|---|---|
| 0 Setup | S00 | Project folder and input check |
| 1 Data preparation | P01–P07, O01, V01, A01 | Cleaning, quality checks, per-minute WiSe data, train/validation/test periods, count checks |
| 2 Forecasting basics | F01–F04 | Forecasting examples, baseline, Ridge |
| 3 WiSe models | M01–M05 | Extra measurements, gradient boosting, LSTM, Chronos-2 (as-is and fine-tuned) |
| 4 WiFi AP logs | O02–O05 | Daily pattern, demand forecasting, SHAP explanations |
| 5 Alerts | C01–C04 | Alert method, consolidation and ranking, link-quality alerts |
| 6 Final test | T01–T03 | Chosen models and settings, unchanged, on the test period |
| 7 Figures | G01 | Report figures, saved to `reports/figures/` |

## Reproducibility

- Train, validation and test periods are split by date. The test period is used once, at the end.
- Thresholds, scaling and fill values are learned from training data only.
- Random seeds are fixed (42). On a GPU, the LSTM and Chronos-2 can differ very slightly between runs.
- Cell V01 checks every prepared count against expected values, and F04 checks the baseline and Ridge errors against confirmed results.
- Settings for every model and the alert method are saved as JSON in `reports/` and `models/`.

## Citation

See `CITATION.cff`, or use **Cite this repository** on GitHub.
