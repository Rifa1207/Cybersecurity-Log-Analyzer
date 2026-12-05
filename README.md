# Cybersecurity Log Analyzer Dashboard

A beginner-friendly defensive cybersecurity capstone prototype. It analyzes user-provided sample authentication logs in the browser and highlights repeated failed login attempts.

## Features
- Dashboard summary: total events, failed logins, unique users, high-priority findings
- Parses simple authentication log lines
- Flags an IP address with 3 or more failed attempts in the loaded data
- Displays event severity and distribution
- Accepts a local `.txt` or `.log` file
- Runs entirely in the browser; no backend or external scanning

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Select **Load Sample** or upload a text log file.
4. Select **Analyze Logs**.

## Sample log format
`2026-12-05 08:02:10 user=admin ip=198.51.100.23 status=FAILED`

Accepted status values: `SUCCESS` and `FAILED`.

## Project structure
- `index.html` — dashboard application
- `sample-data/sample-auth.log` — demonstration data
- `docs/SECURITY_ARCHITECTURE.md` — architecture and design
- `docs/TESTING_REPORT.md` — manual test cases
- `docs/PROJECT_DOCUMENTATION.md` — project report
- `docs/DEMO_SCRIPT.md` — short demo narration

## Security and ethical scope
This is a local educational log-analysis demonstration. It does not scan networks, attack systems, collect credentials, or send log data to a server. Use only logs you own or are explicitly authorized to review. The repeated-failure threshold is a simple demonstration rule, not a complete intrusion-detection system.

## Technology
HTML5, CSS3, and vanilla JavaScript. No external libraries are required.

## Author
Rifa S — Cybersecurity Capstone Project
