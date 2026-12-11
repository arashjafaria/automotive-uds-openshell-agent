# Jenkins CI Setup — Synthetic UDS Validation

This repository includes a `Jenkinsfile` for offline Python diagnostics validation. It does not call the NVIDIA model API or connect to a real ECU.

## Requirements

- Jenkins with a Python-capable agent labelled `aeb-python` (or update the label in the Jenkinsfile).
- Python 3, `venv`, Git and network access to install the test dependencies.
- Jenkins JUnit plugin for published test results.

## Configure the job

1. Create a Jenkins **Pipeline** job named `UDS-Validation-Pipeline`.
2. Select **Pipeline script from SCM** and **Git**.
3. Repository URL: `https://github.com/arashjafaria/automotive-uds-openshell-agent.git`
4. Branch: `*/main`; Script Path: `Jenkinsfile`.
5. Run **Build Now**; inspect **Console Output**, **Test Result**, and archived artifacts.

## Pipeline steps

| Stage | Function |
| --- | --- |
| Checkout | Clean job workspace and fetch version-controlled source |
| Setup | Create fresh Python virtual environment and install requirements |
| Security Scan | Check published synthetic sources for common secret patterns |
| UDS Unit Tests | Execute 10 defined tests, produce JUnit XML and branch/statement coverage |
| Synthetic Reports | Generate two example UDS diagnostic summaries |

**Current verification status:** The Jenkins pipeline is defined in source, but a successful UDS Jenkins build has not yet been independently verified. The project does not claim a coverage percentage or enforce a coverage threshold.

## Test locally

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-dev.txt
PYTHONPATH=original:. .venv/bin/python -m pytest -v \
  tests/test_uds_demo.py original/test_uds_analyzer.py \
  --junitxml=test-results.xml \
  --cov=uds_demo --cov=uds_analyzer --cov-branch \
  --cov-report=term-missing --cov-report=xml:coverage.xml
```

All examples use fabricated data. Do not upload proprietary vehicle logs or credentials.
