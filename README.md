# Log Anomaly Detector

A Python tool that parses authentication and access logs to flag suspicious activity — repeated failed logins, off-hours access, and unusual request spikes. It combines rule-based checks with statistical anomaly scoring (z-score on request frequency) to catch patterns simple thresholds miss, and ships with a lightweight Flask dashboard for reviewing flagged events.

## Features

- **Log parsing** — ingests raw authentication/access logs into structured records (timestamp, source IP, event type, status)
- **Rule-based detection** — flags repeated failed logins from a single IP, off-hours access, and known suspicious patterns
- **Statistical anomaly detection** — uses z-score analysis on request frequency per IP/time window to catch spikes that fixed thresholds would miss
- **Flask dashboard** — a simple web view of flagged events, sortable and filterable
- **CSV export** — flagged events can be exported for further analysis

## Tech Stack

- **Language:** Python
- **Data processing:** Pandas
- **Web framework:** Flask
- **Data source:** [synthetic logs / public dataset — update once finalized]

## Project Structure

```
log-anomaly-detector/
├── data/
│   └── sample_logs.csv          # sample/synthetic log data
├── src/
│   ├── parser.py                # parses raw logs into structured records
│   ├── rules.py                 # rule-based detection checks
│   ├── detector.py              # statistical (z-score) anomaly detection
│   └── dashboard.py             # Flask app for viewing flagged events
├── requirements.txt
└── README.md
```

## Getting Started

### Prerequisites
- Python 3.9+
- pip

### Installation

```bash
git clone https://github.com/Shreyaroshan/log-anomaly-detector.git
cd log-anomaly-detector
pip install -r requirements.txt
```

### Usage

Run the detector against a log file:

```bash
python src/parser.py --input data/sample_logs.csv
```

Launch the dashboard:

```bash
python src/dashboard.py
```

Then open `http://localhost:5000` to view flagged events.

## How Detection Works

1. **Parsing** — raw log lines are parsed into structured records with timestamp, source IP, event type, and status.
2. **Rule-based checks** — flags events like N+ failed logins within a short time window, or access attempts outside normal business hours.
3. **Statistical scoring** — computes a z-score for request frequency per IP over rolling time windows; requests beyond a configurable threshold (e.g., 3 standard deviations) are flagged as anomalous.
4. **Aggregation** — rule-based and statistical flags are merged into a single flagged-events view, shown in the dashboard and exportable as CSV.

## Sample Output

| Timestamp | Source IP | Event | Reason Flagged |
|---|---|---|---|
| 2026-06-14 02:13:04 | 192.168.1.42 | Failed login | 6 failed attempts in 5 min |
| 2026-06-14 03:02:11 | 10.0.0.17 | Access | Off-hours access |
| 2026-06-14 09:45:22 | 172.16.0.5 | Request spike | z-score 4.2 (threshold: 3.0) |

*(update with real output once the tool is run against actual data)*

## Roadmap / Possible Extensions

- Dockerize for consistent deployment
- Support streaming/live log ingestion instead of batch CSV
- Add configurable alerting (email/Slack) for high-severity anomalies

## License

MIT
