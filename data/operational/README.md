# WiFi AP logs: dataset description

## What it is

Operational logs from a network of **public WiFi access points (APs)** across the country. Each AP reports its status to a central monitoring system about every 5 minutes. A report records how many users were connected and how much traffic the AP was carrying at that moment.

The data was provided by the network operator for this project and is used with their permission. It is not publicly available, so the operator is not named. The logs contain **no personal information**: there are no device identifiers, user names or browsing data, only counts and traffic totals per AP.

## Size and coverage

| | |
|---|---|
| Access points | 224 |
| Reports | about 1.46 million unique AP reports |
| Period | 21 October 2023 to 11 December 2023 (about seven weeks) |
| Reporting interval | about every 5 minutes per AP |
| Time zone | East Africa Time (UTC+3) |

## Files in the archive (`AI-data-logs.zip`)

| File | What it holds |
|---|---|
| `AP_data_1.csv` | The main log: one row per AP report |
| `AP_data_2.csv` | Further copies of reports already in `AP_data_1`, with the same columns but no header row |
| `ap_status.csv` | Further copies of reports already in `AP_data_1` |

## Main columns

| Column | Meaning | Example |
|---|---|---|
| `ap_id` | Identifier of the access point | `57` |
| `updated_at` | When the AP sent the report | `2023-10-21 18:05:00` |
| `created_at` | When the monitoring system stored the report | `2023-10-21 18:05:03` |
| `num_clients` | Users connected to the AP at that moment | `12` |
| `upload_throughput` | Upload traffic, in Mbps | `3.4` |
| `download_throughput` | Download traffic, in Mbps | `18.7` |
| `active_uplink` | The type of link connecting the AP to the internet | text label |

## Things to know about the data

- **Reporting gap:** there is a period of about 10 days with no reports from any AP.
- **Flat APs:** 36 APs always report the same user count, so they are probably not reporting real values.
- **Repeated reports:** some reports were stored more than once by the monitoring system.
- **No fault records:** the logs do not say when administrators considered something a real problem.
- **Load, not user experience:** the data shows users and traffic per AP. It does not record signal strength, delays or failed connections for individual users.

## The shared file

`wifi_ap_observations.parquet` holds one row per AP report, with exact repeats merged. It is the file the notebook builds in cell P01, so the notebook can be run from it without the original archive.

| Column | Meaning |
|---|---|
| `ap_id`, `updated_at`, `num_clients`, `active_uplink`, `upload_throughput`, `download_throughput` | As described above |
| `created_at_min`, `created_at_max` | When the first and last stored copies of the report were saved |
| `source_record_count` | How many stored copies of the report existed |
| `source_file` | The archive file the report came from (`AP_data_1.csv`) |

All times are in East Africa Time (UTC+3).

## Terms of use

Shared with the permission of the network operator, for research and teaching use.
