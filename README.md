# Privacy-Preserving Fraud Detection System
## Project Architecture, Implementation and Setup Guide

## 1. Project Overview

This project is a service-oriented fraud-detection pipeline for UPI-style payments. It combines transaction signals held by a payment gateway and three participating institutions—SBI, HDFC and NPCI—without requiring the institutions to disclose their raw account data to one another.

The system uses **secure multi-party computation (MPC)** through MP-SPDZ. Each participant contributes its private feature values, and the parties jointly compute a fraud-risk score. Only the resulting score is revealed to the decision engine, which returns **APPROVE**, **REVIEW** or **REJECT**.

### Why MPC is useful here

A coordinated fraud ring may use accounts at different banks while reusing a device or exhibiting related behaviour. No individual bank may have enough information to identify the pattern. MPC allows the system to evaluate signals across institutions without exposing each institution's raw account data to the others.

### Model

The fraud classifier is a trained logistic-regression model with 35 input features. Its weights and bias are converted into public constants ahead of time. At runtime, the feature values supplied by the participants remain secret within the MPC computation.

The circuit computes:

\[
\text{logit} = \text{bias} + \sum_i (\text{weight}_i \times \text{feature}_i)
\]

The final logit is revealed and converted to a probability by the MPC integration layer.

## 2. System Architecture

```text
                         Payment Request
                                |
                                v
                     +---------------------+
                     | Gateway :8000       |
                     | Owns 15 features    |
                     +----------+----------+
                                |
                      Broadcast transaction
                                |
              +-----------------+-----------------+
              |                 |                 |
              v                 v                 v
        +-----------+     +-----------+     +-----------+
        | SBI :8001 |     | HDFC :8002|     | NPCI :8003|
        | Local     |     | Local     |     | Local     |
        | features  |     | features  |     | features  |
        +-----+-----+     +-----+-----+     +-----+-----+
              |                 |                 |
              +-----------------+-----------------+
                                |
                                v
                     +---------------------+
                     | Orchestrator :8010  |
                     | Collects features   |
                     | and coordinates MPC |
                     +----------+----------+
                                |
                                v
                     +---------------------+
                     | MPC Integration     |
                     | MP-SPDZ computation |
                     +----------+----------+
                                |
                                v
                     +---------------------+
                     | Decision Engine     |
                     | APPROVE / REVIEW /  |
                     | REJECT              |
                     +---------------------+
```

The gateway receives the payment request and broadcasts it to the three participants. Each participant prepares features from its own records. The orchestrator collects the feature sets, invokes the MPC computation and passes the resulting risk score to the decision engine.

## 3. Repository Structure

```text
shared/            Shared Pydantic models, constants and utilities
gateway/           Payment gateway; entry point on port 8000
participants/      SBI, HDFC and NPCI services on ports 8001–8003
orchestrator/      Coordinates participants, MPC and decisions on port 8010
mpc_integration/   MP-SPDZ integration and model constants
decision_engine/   Converts risk scores into decisions
ai_layer/          Placeholder interface for behavioural biometrics
dashboard/         Optional JSON dashboard on port 8020
scripts/           Mock-data generation
mpc_review/        Duplicate project tree; top-level folders are authoritative
```

Only five core processes run: the gateway, three participant services and the orchestrator. The dashboard is an optional sixth process. `decision_engine` and `mpc_integration` are importable Python modules, not independent services.

## 4. Component Responsibilities

### 4.1 `shared/` — common contracts

- `constants.py`: enums, service ports and decision thresholds.
  - Gateway: `8000`
  - SBI: `8001`
  - HDFC: `8002`
  - NPCI: `8003`
  - Orchestrator: `8010`
  - Dashboard: `8020`
  - Reject threshold: `0.85`
  - Review threshold: `0.5`
- `models.py`: Pydantic request and response models, including `PaymentRequest`, `TransactionMessage`, `PrepareResponse`, `EvaluateResponse` and `SessionRecord`.
- `api_contracts.py`: endpoint-to-model reference.
- `utils.py`: transaction/session ID generators and timestamped logging.

### 4.2 `gateway/` — payment entry point

The gateway exposes `POST /payment` and owns 15 of the model's 35 features. These are derived from the payment request and gateway-side lookups, including timestamp, amount, device history, merchant category and IP heuristics.

Key elements:

- `compute_gateway_features()` computes the gateway-owned features and returns the raw amount required for `amount_vs_avg_ratio`.
- `device_history.json` stores known devices and a running `device_changes_30d` counter. The demo uses a monotonically increasing counter rather than a true rolling 30-day window.
- `merchant_categories.json` maps merchant names to categories.
- `GET /features?txn_id=...` allows the orchestrator and AI layer to retrieve the gateway's computed features.

After feature computation, the gateway sends the transaction to all three participants through `POST /transaction`, waits for their acknowledgements, and calls the orchestrator's `POST /evaluate`.

### 4.3 `participants/` — SBI, HDFC and NPCI

`participants/common.py` provides a shared FastAPI application factory and feature-computation functions.

**SBI and HDFC**

`make_bank_feature_fn` computes sender-side or receiver-side features from the institution's own account records in `mock_data.json`. Each bank reports its resolved role for the transaction.

The additional fields `flagged_suspicious` and `device_match` are returned for inspection in session records. They are informational and are **not** inputs to the MPC model.

**NPCI**

NPCI acts as the UPI switch/routing layer rather than an account-holding bank. Its mock data maps account IDs to `failed_attempts_24h`. It reports this value and a derived `failed_attempt_risk` flag for the sender account.

**Participant endpoints**

- `POST /transaction`: receives and stores a pending transaction.
- `POST /prepare`: computes and returns the participant's features and role for a transaction/session.
- `GET /status?txn_id=...`: reports whether the transaction has been prepared.

### 4.4 `orchestrator/` — coordination

`POST /evaluate` performs the following steps:

1. Creates a `SessionRecord`.
2. Calls each participant's `/prepare` endpoint in parallel.
3. Retrieves gateway features through `GET /features`.
4. Reshapes the inputs into the `{sender, receiver, npci, gateway}` structure expected by `mpc_integration.main.compute_risk()`.
5. Calls `compute_risk()`.
6. If MP-SPDZ is unavailable or computation fails, logs the reason and uses `risk=None`.
7. Calls `decision_engine.decide(risk)` and stores the decision in the session.

`GET /session/{id}` and `GET /sessions` expose session records for debugging and demonstrations, including the features reported by each participant.

### 4.5 `mpc_integration/` — secure computation

The MPC integration has been verified end to end with **MP-SPDZ v0.4.3**. The following reference transactions were run through the HTTP pipeline:

| Transaction | Risk score | Decision |
|---|---:|---|
| SBI001 → HDFC001, ₹25,000 | 0.111 | APPROVE |
| SBI004 → HDFC004, ₹71,524; shared device `dev-RING004` | 0.977 | REJECT |

**Important files**

| File | Responsibility |
|---|---|
| `generate_model_constants.py` | Generates constants from trained model artifacts and validates the folded model. |
| `model_constants.py` | Auto-generated feature order, ownership, folded weights/bias, logit threshold and label-encoder classes. Do not edit manually. |
| `mpc/fraud_score.mpc` | MP-SPDZ secure-computation program. |
| `render_mpc_script.py` | Inserts gateway public-feature values into the MPC program template for a transaction. |
| `main.py` | Implements `compute_risk()`, supplies party inputs, compiles/runs MP-SPDZ and converts the revealed logit to a probability. |

#### MPC design decisions

1. **Folded model weights**

   The `StandardScaler` transformation is folded into the logistic-regression weights and bias. This avoids performing standardization divisions inside MPC.

   For each feature:

   \[
   w'_i = \frac{w_i}{s_i}
   \]

   \[
   b' = b - \sum_i \frac{w_i \mu_i}{s_i}
   \]

   The resulting model operates directly on raw feature values. The implementation was checked against scikit-learn on 500 random points and against a plaintext computation using matched inputs.

2. **Logit threshold instead of sigmoid inside MPC**

   Since sigmoid is monotonic:

   \[
   \sigma(z) \ge t \iff z \ge \ln\left(\frac{t}{1-t}\right)
   \]

   The MPC circuit therefore compares the logit with the corresponding logit-space threshold. The sigmoid is applied in plaintext after the logit is revealed.

3. **Party slots represent transaction roles**

   SBI and HDFC are assigned sender and receiver slots according to their role in the current transaction. The orchestrator resolves this from each participant's `/prepare` response. NPCI always uses player 2.

#### MP-SPDZ configuration and implementation findings

Two issues were identified during real compilation and execution:

- **Fixed-point range:** `sfix.set_precision(16, 31)` is insufficient for transaction values such as ₹25,000. The implementation uses `sfix.set_precision(16, 48)`. `cfix` has separate precision settings, so it must also use `cfix.set_precision(16, 48)`.
- **Ring compilation:** The divisions used by `amount_vs_avg_ratio` and `txn_velocity_ratio` require `compile.py -R 128`. The default prime-field compilation and `-R 64` are unsuitable for this program.

Run the following once inside the MP-SPDZ checkout to generate the three player certificates required by `Scripts/ring.sh`:

```bash
Scripts/setup-ssl.sh 3
```

**Precision behaviour**

The revealed logit can differ from an exact plaintext result by approximately `0.005` because of fixed-point rounding across 35 multiply-accumulate operations. In the tested case, MP-SPDZ returned `29.7525` while plaintext Python returned `29.7574`.

Enabling `sfix.round_nearest = True` did not measurably reduce the error and increased MPC rounds from 124 to 401, so it remains disabled.

### 4.6 `decision_engine/` — decision thresholds

`decide(risk)` applies the following rules:

| Condition | Decision |
|---|---|
| `risk is None` | REVIEW |
| `risk >= 0.85` | REJECT |
| `risk >= 0.5` | REVIEW |
| Otherwise | APPROVE |

A `None` risk indicates that MPC is unavailable or failed. The thresholds are defined in `shared/constants.py` and should be calibrated when representative risk scores are available.

### 4.7 `ai_layer/` — behavioural biometrics placeholder

`behavioral_biometrics.py` is an unfinished interface intended for a collaborator's behavioural-biometrics signal. `compute_behavioral_score()` currently raises `NotImplementedError`.

Do not connect this module to the orchestrator until the signal set and output format have been agreed upon.

### 4.8 `dashboard/` — optional dashboard

The optional service runs on port `8020` and provides a minimal `GET /sessions` JSON passthrough to the orchestrator. It does not include a full frontend.

### 4.9 `scripts/generate_mock_data.py` — test data

The script generates deterministic mock data using a fixed seed:

- 100 accounts each for SBI and HDFC.
- Approximately 20 suspicious accounts per bank.
- Eight suspicious accounts share a device fingerprint across both banks to represent a coordinated fraud ring.
- NPCI data is generated from the same run, with elevated `failed_attempts_24h` for suspicious accounts, including ring accounts.

Regenerate the data with:

```bash
python scripts/generate_mock_data.py
```

## 5. Setup and Installation

### 5.1 Prerequisites

- Python 3.9 or later.
- `pip`.
- Linux or macOS for building/running MP-SPDZ. MP-SPDZ is not natively supported on Windows.

### 5.2 Install Python dependencies

From the project root:

```bash
pip install -r requirements.txt
```

This installs the service dependencies: FastAPI, Uvicorn, HTTPX and Pydantic.

The model-constant generation script additionally requires `joblib` and `numpy`. These are only needed when regenerating constants from a retrained model; the checked-in `model_constants.py` is already available.

### 5.3 Generate mock data (optional)

The repository already includes mock data. Regenerate it only if a fresh deterministic dataset is required:

```bash
python scripts/generate_mock_data.py
```

## 6. Run the System

Start each service in a separate terminal. The order matters.

### Step 1 — Start the participant services

```bash
python participants/sbi/main.py
python participants/hdfc/main.py
python participants/npci/main.py
```

Ports: `8001`, `8002` and `8003`.

### Step 2 — Start the orchestrator

```bash
python orchestrator/main.py
```

Port: `8010`.

### Step 3 — Start the gateway

```bash
python gateway/main.py
```

Port: `8000`.

### Step 4 — Start the dashboard (optional)

```bash
python dashboard/main.py
```

Port: `8020`.

At this stage, the services can complete the request pipeline, but without MP-SPDZ configured the risk is `null` and the decision is `REVIEW`.

Test the pipeline:

```bash
curl -X POST http://localhost:8000/payment \
  -H "Content-Type: application/json" \
  -d '{"from_account":"SBI001","to_account":"HDFC001","amount":50000,"timestamp":"2026-07-11T10:00:00Z","device_id":"dev123","merchant":"Amazon"}'
```

Inspect the session and participant-reported features:

```bash
curl http://localhost:8010/session/<session_id>
```

## 7. Enable Real MP-SPDZ Computation

### Step 1 — Install MP-SPDZ

Download a release or build MP-SPDZ from:

<https://github.com/data61/MP-SPDZ>

The integration was verified with **MP-SPDZ v0.4.3**. Use this version to reproduce the reference results; other versions may require adjustments.

### Step 2 — Generate player certificates

From the MP-SPDZ checkout:

```bash
cd "$MPSPDZ_HOME"
Scripts/setup-ssl.sh 3
```

### Step 3 — Set the MP-SPDZ path

```bash
export MPSPDZ_HOME=/path/to/your/MP-SPDZ
```

Set this variable in the shell used to start the orchestrator. The orchestrator invokes MP-SPDZ through `mpc_integration/main.py`.

### Step 4 — Regenerate model constants only if the model was retrained

The checked-in constants are ready to use. Skip this step unless the underlying model has changed.

If retraining has occurred, point `AI_ARTIFACTS_DIR` to the directory containing `lr_model.joblib`, `scaler.joblib`, `threshold.joblib` and `label_encoders.joblib`:

```bash
export AI_ARTIFACTS_DIR=/path/to/your/model/artifacts
python mpc_integration/generate_model_constants.py
```

The script recalculates the folded weights, bias, logit threshold and label-encoder classes. It also compares 500 random predictions against scikit-learn and refuses to write the constants if the folded model does not reproduce the trained model's decisions.

### Step 5 — Restart the pipeline

Restart the participant services, orchestrator and gateway in that order, ensuring `MPSPDZ_HOME` is set in the orchestrator's environment.

The orchestrator should now run the real MPC computation instead of falling back to `REVIEW`.

## 8. Test and Verify the MPC Pipeline

### 8.1 Legitimate-looking transaction

Use an account's known device:

```bash
curl -X POST http://localhost:8000/payment \
  -H "Content-Type: application/json" \
  -d '{"from_account":"SBI001","to_account":"HDFC001","amount":25000,"timestamp":"2026-07-11T10:00:00Z","device_id":"dev-589933","merchant":"Amazon"}'
```

Expected result:

- Risk score: approximately `0.111`
- Decision: `APPROVE`

### 8.2 Fraud-ring transaction

Use the shared device associated with the suspicious accounts:

```bash
curl -X POST http://localhost:8000/payment \
  -H "Content-Type: application/json" \
  -d '{"from_account":"SBI004","to_account":"HDFC004","amount":71524,"timestamp":"2026-07-11T10:05:00Z","device_id":"dev-RING004","merchant":"Unknown Merchant"}'
```

Expected result:

- Risk score: approximately `0.977`
- Decision: `REJECT`

Inspect the resulting session:

```bash
curl http://localhost:8010/session/<session_id>
```

For the fraud-ring transaction, SBI and HDFC should each report `flagged_suspicious: true` and `device_match: 1` in their own feature blocks. These fields are informational and are not model inputs. NPCI independently reports its `failed_attempts_24h` signal.

## 9. Troubleshooting

| Symptom | Likely cause / action |
|---|---|
| Every transaction returns `risk: null` and `REVIEW` | `MPSPDZ_HOME` is unset, set in a different shell, or points to an invalid MP-SPDZ checkout. |
| Gateway immediately returns `502` | One or more participant services are not running or cannot be reached on their expected ports. |
| Orchestrator reports `no participant reported role(s)` | The participant's `mock_data.json` does not contain the account, so the participant cannot resolve its sender/receiver role. |
| MP-SPDZ compilation fails on division/ring errors | Confirm compilation uses `-R 128` and that `Scripts/setup-ssl.sh 3` has been run. |
| `sfix` overflow or an incorrect logit | Confirm both `sfix.set_precision(16, 48)` and `cfix.set_precision(16, 48)` are configured. |

### Isolate MP-SPDZ compilation problems

If a different MP-SPDZ version fails to compile the program, test the generated MPC source independently before restarting the full service pipeline:

```bash
cd "$MPSPDZ_HOME"

python3 -c "
import sys
sys.path.insert(0, '/path/to/this/project')
from mpc_integration.render_mpc_script import render

gw = {n: 0.0 for n in [
    'hour', 'day_of_week', 'is_weekend', 'is_night', 'log_amount',
    'is_large_txn', 'is_round_amount', 'is_new_device', 'device_change_30d',
    'device_change_risk', 'foreign_ip', 'sender_bank', 'receiver_bank',
    'merchant_category', 'ip_country'
]}

open('Programs/Source/fraud_score.mpc', 'w').write(
    render(gw, amount=1000)
)
"

python3 compile.py -R 128 fraud_score
```

Replace `/path/to/this/project` with the actual project directory.

## 10. Limitations and Future Work

- **Behavioural biometrics:** `ai_layer/behavioral_biometrics.py` is a placeholder. The signal definitions and output contract must be finalized before integration.
- **Mock data:** The current datasets are deterministic demonstration data, not production banking data.
- **Device history:** The demo's `device_changes_30d` counter is cumulative rather than a true rolling 30-day measure.
- **Dashboard:** The current dashboard is a JSON passthrough, not a full user interface.
- **Decision thresholds:** The `0.5` and `0.85` thresholds should be evaluated and calibrated against representative data.
- **MPC precision:** Fixed-point arithmetic introduces a small numerical difference from plaintext computation. The observed difference is approximately `0.005` in the documented test.
- **Deployment:** The current setup is a local multi-process demonstration. Production deployment would require additional work around authentication, service security, monitoring, key/certificate management, data governance and operational reliability.

---

## Appendix: Key Implementation Facts

- Model: logistic regression with 35 features.
- Feature ownership: gateway owns 15 features; the remaining features are supplied by participant institutions.
- MPC framework: MP-SPDZ v0.4.3.
- MPC party mapping: sender = player 0, receiver = player 1, NPCI = player 2.
- Compilation: `compile.py -R 128`.
- Fixed-point precision: `sfix` and `cfix` both use `(16, 48)`.
- Fallback behaviour: MPC unavailable or failed → `risk=None` → `REVIEW`.
- Core processes: gateway, SBI, HDFC, NPCI and orchestrator.
- Optional process: dashboard.
