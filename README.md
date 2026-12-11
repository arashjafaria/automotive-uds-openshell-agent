# Automotive UDS AI Agent — NVIDIA Nemotron & OpenShell

**Automotive diagnostics × AI-agent engineering | NVIDIA Nemotron · NVIDIA OpenShell · OpenCode · Python · UDS · Jenkins**

A personal engineering project exploring **AI-assisted analysis of synthetic automotive UDS diagnostic responses**. I configured a specialist OpenCode agent to use a **pretrained NVIDIA Nemotron model through OpenRouter**, with NVIDIA OpenShell used to sandbox the agent environment in the original exercise. The repository also contains reproducible Python-based offline diagnostics examples and automated tests.

> **Model integration, not model training:** I configured and used a pretrained Nemotron model; I did not train or fine-tune an NVIDIA model. Only fabricated automotive examples are used.

## System architecture

```text
                    Synthetic UDS diagnostic examples
                                    |
                 +------------------+------------------+
                 |                                     |
                 v                                     v
       Python UDS analyzers                   OpenCode specialist agent
       original/ + uds_demo.py                agents/automotive-uds.md
                 |                                     |
                 v                                     v
       Tests and synthetic reports           OpenRouter model API
                 |                                     |
                 v                                     v
       Jenkins offline validation           NVIDIA Nemotron (pretrained)
                                                       |
                                             Explanations / analysis

         OpenShell was used to sandbox the original agent execution.
```

The OpenCode configuration restricts requested tools (for example, allowing file reads and requiring approval for shell commands or edits). **OpenShell runtime policy is separate** and is not included here as a complete deployable sandbox configuration. External model requests may leave the sandbox.

## What I implemented and explored

- **Automotive UDS:** interpretation of simplified positive and negative response payloads, service IDs and Negative Response Codes (NRCs).
- **NVIDIA AI-agent tooling:** OpenCode specialist instructions, pretrained Nemotron model routing through OpenRouter and OpenShell sandbox concepts.
- **Python verification:** original analyzer with **4 unit tests**, plus a separate synthetic demonstration classifier with **6 unit tests**.
- **CI/CD:** version-controlled Jenkins pipeline for Python tests, common secret-pattern scanning, JUnit/coverage reporting and generated synthetic summaries.
- **Data boundaries:** synthetic diagnostic examples only; no customer traces, actual ECUs, company data or private model credentials.

### Example UDS responses

| Synthetic payload | Interpretation |
| --- | --- |
| `62 F1 90 ...` | Positive response to `0x22` ReadDataByIdentifier |
| `7F 22 31` | Negative response to `0x22`: NRC `0x31` Request Out Of Range |
| `7F 27 33` | Negative response to `0x27`: NRC `0x33` Security Access Denied |

These are **already reassembled illustrative UDS payloads**, not raw CAN frames or full ISO-TP traces.

## Offline validation

The Python examples run **without Nemotron, OpenRouter, or an API key**:

```bash
git clone https://github.com/arashjafaria/automotive-uds-openshell-agent.git
cd automotive-uds-openshell-agent
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements-dev.txt
PYTHONPATH=original:. .venv/bin/python -m pytest -q
python3 uds_demo.py examples/synthetic_uds_responses.csv
```

**Verified in Jenkins test-stage output (11 December 2026):** **10/10 unit tests passed** (4 original + 6 demonstration) in **0.22 s**. Combined statement/branch coverage: **85%** (original analyzer: **91%**; standalone demo: **80%**). JUnit XML and coverage XML were generated. The Jenkins console confirmed **Finished: SUCCESS** for the complete offline CI pipeline. These results do not verify hosted NVIDIA agent execution.

### Jenkins pipeline

The [Jenkinsfile](Jenkinsfile) defines clean checkout, Python environment setup, a synthetic-source security scan, unit tests with JUnit and statement/branch coverage reports, and example report artifacts. The UDS **test stage** has been verified from the Jenkins console output: 10 tests passed with 85% combined coverage. The complete Jenkins pipeline ended with **`Finished: SUCCESS`**; **no coverage gate** is enforced. See [Jenkins setup](JENKINS_SETUP.md).

## Repository guide

| Path | Purpose |
| --- | --- |
| [Agent configuration](agents/automotive-uds.md) | OpenCode automotive specialist and requested permissions |
| [Original analyzer](original/uds_analyzer.py) | Original synthetic UDS response analysis code |
| [Original tests](original/test_uds_analyzer.py) | Four tests for the original analyzer |
| [Standalone demo](uds_demo.py) | Separate synthetic payload classifier |
| [Demo tests](tests/test_uds_demo.py) | Six tests for the demonstration |
| [Synthetic CSV](examples/synthetic_uds_responses.csv) | Fabricated response examples |
| [Jenkinsfile](Jenkinsfile) | Offline test and report pipeline |
| [Security policy](SECURITY.md) | Safe handling of diagnostic data and credentials |

## Engineering scope and limitations

This portfolio explores the interface between automotive diagnostic analysis and AI-agent orchestration. It does **not** implement CAN/CAN-FD capture, ISO-TP transport, ECU flashing, live-vehicle diagnostics, production agent deployment, model fine-tuning, or safety certification. The example analyzers and CI pipeline are separate from the hosted-model interaction.
