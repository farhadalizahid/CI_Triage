# CI Failure Triage Assistant

A Python tool that analyzes CI/CD log files, matches them against known
failure patterns, and suggests likely causes and fixes.

## Features
- Keyword-based pattern matching from a YAML file
- Confidence score per match, sorted highest first
- Severity levels (critical, high, medium, low) with colored output
- Extracts ERROR/FATAL lines with surrounding context
- Single-log and batch analysis (ci_triage.py, batch_triage.py)

## Project Structure

ci_triage/
├── ci_triage.py        # analyze one log
├── batch_triage.py     # analyze all logs in a folder
├── logs/               # sample failure logs
├── patterns/
│   └── failure_patterns.yaml
└── output/             # generated reports


## Installation
bash
git clone https://github.com/<your-username>/ci_triage.git
cd ci_triage
pip install -r requirements.txt


## Usage
bash
python3 ci_triage.py logs/build_failure_1.log
python3 batch_triage.py


## Pattern Format
yaml
patterns:
  - name: Docker build failure
    severity: high
    keywords: ["docker build", "failed to solve"]
    suggestions:
      - Check the Dockerfile syntax


## How It Works
1. Loads patterns from YAML
2. Reads the log and counts keyword matches per pattern
3. Ranks matches by score
4. Prints a report with severity, suggestions and error context

## Future Improvements
- Regex support in patterns
- JSON output
- Unit tests with pytest
- ML-specific failure patterns (CUDA OOM, schema mismatch, model registry errors)
