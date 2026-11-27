# Real-Time Fraud Detection System

[![tests](https://github.com/Ankush-Manhas840/fraud-detection-realtime/actions/workflows/tests.yml/badge.svg)](https://github.com/Ankush-Manhas840/fraud-detection-realtime/actions/workflows/tests.yml)

A small version of a payment-company fraud pipeline, running live in the cloud: stream transactions, build live features, score them with a model served by FastAPI, explain and monitor every decision.

<p align="center"><img src="docs/project-overview.svg" alt="Project overview: pipeline stages with status, progress by phase, and key findings so far" width="100%"></p>

<p align="center"><img src="docs/img/demo.gif" alt="Live dashboard: purchases being checked, latest alerts with reasons, then Try it yourself: a normal purchase looks normal, the same purchase at a new shop, abroad, with 4 purchases in the last hour raises a fraud alert" width="100%"></p>

### Watch: how it works in 78 seconds

[![Whiteboard explainer: one purchase travels through Kafka, Redis, 9 clues and the model, which scores it 0.9988 and raises a fraud alert](docs/img/whiteboard-explainer.jpg)](docs/video/fraud-whiteboard.mp4)

A narrated, hand-drawn walk through the whole system (click the picture to play). Music: "Bell Beats" by BuytheField (CC0); sounds: CC0 recordings from Freesound.

**▶ Live demo: [fraud-check.streamlit.app](https://fraud-check.streamlit.app/)**: purchases flow through real cloud Kafka (Aiven) and Redis (Redis Cloud) into the model, one per second. Try your own purchase in *Try it yourself*.

**Status: finished and running live.** A producer sends purchases into Kafka, a consumer loads each card's memory from Redis, builds the 9 features, calls the FastAPI model and saves the memory back. Every decision is logged to SQLite, checked for drift with Evidently and shown on a Streamlit dashboard, and GitHub Actions runs the tests on every push. The consumer can stop and restart without losing card history or skipping purchases. Replaying 180,000 purchases from unseen customers caught 33 of 78 frauds, matching the offline results ([details](#live-pipeline-runs)). The project moved from PaySim to IBM TabFormer after EDA showed PaySim's users never repeat and its balance columns leak the label ([why](#why-not-paysim)).

## Architecture

<p align="center"><img src="docs/img/architecture.svg" alt="Seven stages from data to dashboard, all built: data, features, model, API, streaming, monitoring and dashboard" width="100%"></p>

A producer replays purchases in time order into a Kafka topic. A consumer keeps each card's recent history in Redis, builds the 9 features for each new purchase, and sends them to the FastAPI `/predict` endpoint, which loads the saved model and returns a score and a decision. Every prediction is logged to SQLite for drift checks (Evidently) and shown on a Streamlit dashboard.

### The journey of one purchase

<p align="center"><img src="docs/img/transaction-journey.svg" alt="Nine numbered steps: a purchase happens, Kafka holds it, the consumer picks it up, Redis gives the card's memory, 9 features are built, the model scores 0.9988 and raises an alert, memory is updated, the decision is saved to SQLite, and the dashboard shows it" width="100%"></p>

### What each part sends to the next

<p align="center"><img src="docs/img/pipeline-graph.svg" alt="Node graph of the live pipeline: producer sends a purchase into Kafka; the consumer loads the card's memory from Redis and builds 9 typed features; FastAPI scores them and returns fraud_score and is_fraud; results go to SQLite and the Streamlit dashboard" width="100%"></p>

Each box is one part of the system; each coloured wire is one value passing between them, coloured by its type. The 9 wires in the middle are the exact features the model receives for every purchase.

## Tech stack

| Area | Tool | Status |
|---|---|---|
| Language | Python 3.10+ | used |
| Data | pandas, NumPy, Parquet | used |
| Models | scikit-learn logistic regression (chosen), XGBoost (compared) | used |
| API | FastAPI, Pydantic, Uvicorn | used |
| Testing | pytest, FastAPI `TestClient`, GitHub Actions CI | used |
| Config | YAML (`pyyaml`) | used |
| Streaming | Kafka (via Docker), `confluent-kafka` | used |
| Online feature state | Redis (via Docker), `redis-py` | used |
| Containers (local only) | Docker, Docker Compose | used |
| Prediction log | SQLite (Python `sqlite3`) | used |
| Drift monitoring | Evidently | used |
| Dashboard | Streamlit (live view + Try it yourself) | used |

Dropped from the original plan: LightGBM and Isolation Forest (XGBoost already showed that a more complex model generalised worse here), SHAP (logistic regression weights explain each score directly) and MLflow (the comparison table below records every model).
## Dataset

[IBM TabFormer credit card transactions](https://github.com/IBM/TabFormer): realistic **synthetic** card transactions from IBM research ([paper](https://arxiv.org/abs/1910.03033)). 24,386,900 transactions from 2,000 people and 6,139 cards, 1991 to 2020, with 29,757 frauds (about 12 in 10,000).

The data is **not committed**. Download it from the [IBM Box link](https://ibm.box.com/v/tabformer-data), extract `transactions.tgz`, and save `card_transaction.v1.csv` in `data/raw/`.

The file is sorted by user, so loading the first 3 million rows (`nrows=3_000_000`) gives complete histories for about 252 people and fits in 8 GB of RAM (about 460 MB in memory, compared with 3.7 GB for the full file).

### Why not PaySim

The project started on [PaySim](https://www.kaggle.com/datasets/ealaxi/paysim1). EDA in [`notebooks/01_eda.ipynb`](notebooks/01_eda.ipynb) showed two problems for a real-time, per-user system:

- **Users do not repeat.** 6,353,307 of 6,362,620 transactions have a different sender, so per-user features (the point of the Redis state) have no history to count.
- **The balance columns leak the label.** Fraud transactions were cancelled, so their balances were never updated (details below).

TabFormer has about 10,860 transactions per person (median), real timestamps and no balance columns.

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate        # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Download the TabFormer data as described in [Dataset](#dataset) and save it as `data/raw/card_transaction.v1.csv`.

## EDA findings: TabFormer

Analysis in [`notebooks/01b_eda_ibm.ipynb`](notebooks/01b_eda_ibm.ipynb), on the first 3,000,000 rows (about 252 people).

### Cleaning

- Column names lowercased, spaces replaced with `_`, `?` removed.
- `amount` stored as text like `$134.09`: removed the `$` and converted to a number.
- `is_fraud` stored as `Yes`/`No`: converted to 1 and 0.
- `year`, `month`, `day` and `time` joined into one `timestamp`. The data covers June 1995 to February 2020. Rows are grouped by user and card, not sorted by time overall, so sorting is needed before building time-window features.

### Data quality

- **Missing values are explained, not errors.**
  - `errors` is empty when the payment had no error.
  - `merchant_state` and `zip` are empty for online purchases, which have no physical shop (377,485 online purchases, compared with 378,407 missing states).
  - `zip` is also empty for purchases in other countries, where `merchant_state` holds the country name (Mexico, Canada, Italy and others).
- **8 duplicate rows**, mostly the same card, shop, amount and minute with the error "Insufficient Balance". They look like a person retrying a declined payment, so they are kept.
- **143,440 negative amounts** (about 5 in 100). They look like refunds: the same amount at the same shop right after a purchase. Fraud among them is about 8 in 10,000, compared with about 11 in 10,000 overall, so refunds are not a fraud signal. Kept.
- **1,921 zero amounts**, 3 of them fraud. Not yet explained.

### Target

- 3,421 frauds in 3,000,000 transactions (about 11 in 10,000). A model that always says "not fraud" would be 99.89% accurate and catch nothing, so the model will be judged on precision, recall and PR-AUC.
- Fraud is spread across 163 of about 252 people, so it is not concentrated in a few users. The `user` and `card` numbers will not be used as features.

### A fraud burst

The first fraud (user 0, card 0, November 2015) is 7 frauds in a row in about one day. Compared with this person's normal purchases (card swiped at the same few local shops, mostly groceries), every fraud was:

- online,
- at a different shop each time, with a different type of shop each time,
- close together in time.

Feature ideas from this: online purchase, a shop the card has never used before, and the number of purchases by the card in the last hour or day.

Because the simulation never blocks a stolen card, fraud comes in bursts. A random train/test split would put parts of the same burst in both sets, so the split will be by time.

### Which clues separate fraud from normal purchases

Each clue was compared between fraud and normal purchases. Rates are frauds per 10,000 purchases; the overall rate is about 11.

<p align="center"><img src="docs/img/eda-clues.svg" alt="Frauds per 10,000 purchases: jewellery shops 608, electronics 562, abroad 391, first visit to a shop 155, online 52, all purchases 11" width="100%"></p>

| Clue | What was found | Use it? |
|---|---|---|
| `outside_us` (no US zip, country name in `merchant_state`) | 391 abroad against 9 at home, **about 45 times riskier**. Under 1% of purchases but about a quarter of all fraud. | Yes |
| `new_shop` (card has never used this shop before) | 155 against 5.5, **about 28 times riskier**. 4% of purchases but over half of all fraud. | Yes |
| `use_chip` | Online 52, chip 8, swipe 5. Online fraud only needs the card number. | Yes |
| `mcc` (type of shop) | Jewellery 608, electronics 562, furniture 442, antiques 312: expensive goods that are easy to resell. Groceries and fuel are very low. | Yes, as a category |
| `gap_minutes` (time since the card's previous purchase) | Middle gap about 2 hours for fraud against 8 hours for normal. A quarter of frauds come within 25 minutes. | Yes |
| `amount` | Middle fraud purchase $70 against $30 for normal, but fraud avoids very large purchases. | Yes |
| `hour` | Highest from 11 am to 2 pm (about 19), lowest from 8 pm to midnight (about 2). Not a night-time pattern: the simulation models fraudsters working regular hours. | Yes |
| `year` | Jumps between 0 and 28 because fraud comes in bursts and there are few people. A model also has to work on future years. | No |

<p align="center"><img src="docs/img/eda-hour.svg" alt="Fraud per 10,000 purchases by hour: highest around noon at 18.6, lowest at 11 pm at 2.1, average 11" width="100%"></p>

`new_shop` and `gap_minutes` come from each card's own history (rows sorted by user, card and time). In the live system they are exactly what Redis will keep per card.

**Not used as features:** `year`, `user`, `card`, the raw `timestamp`, and `merchant_name` (only used to build `new_shop`).

### Before training

- Split by time, not randomly, because fraud comes in bursts on the same card.
- `mcc` and `use_chip` are categories and need encoding.
- Each card's first purchase has no `gap_minutes`.
- The dataset does not say which time zone timestamps use; training and live scoring must use the same one.
- Judge the model with precision, recall and PR-AUC, not accuracy.

## EDA findings: PaySim (dataset dropped)

Full analysis in [`notebooks/01_eda.ipynb`](notebooks/01_eda.ipynb). The data has 6,362,620 transactions over 743 steps (1 step = 1 hour, about 30 days), with 8,213 frauds.

### 1. Fraud only happens in two transaction types

All 8,213 frauds are `CASH_OUT` (4,116) or `TRANSFER` (4,097). There is no fraud in `PAYMENT`, `CASH_IN` or `DEBIT`. Any fair comparison between fraud and normal transactions has to use only these two types.

### 2. Following the money does not work in PaySim

Fraud is described as "take over an account, transfer the money to another account, then cash out". I checked whether the accounts that receive fraud transfers ever send money on:

- Of 4,097 fraud transfers, only **8** receivers ever appear as a sender anywhere in the data.
- **7** of those 8 sent money *before* they received the fraud money, so it cannot be the stolen money moving on.
- The **1** that sent afterwards moved 18,091 out of 1,282,971 received, in a transaction not marked as fraud.

**Conclusion:** PaySim does not model money moving through a chain of accounts. Features based on an account's history are not useful here, so the model has to judge each transaction from its own row.

### 3. The receiver balance columns leak the answer

In fraud rows the receiver's balance often does not change even though money was sent (`oldbalanceDest == newbalanceDest`):

<p align="center"><img src="docs/img/paysim-leak.svg" alt="Receiver balance unchanged: fraud 49.8 percent, all normal 36.4 percent, normal transfers and cash-outs 0.06 percent" width="100%"></p>

| Group | Receiver balance unchanged |
|---|---|
| Fraud | 49.8% |
| All normal transactions | 36.4% |
| Normal `CASH_OUT` and `TRANSFER` only | 0.06% |

The first comparison made the pattern look weak. Normal transactions include about 2.15 million payments to merchants (names starting with `M`), whose balances are never recorded and are always 0. With those removed, the gap is hundreds of times larger.

The [dataset page](https://www.kaggle.com/datasets/ealaxi/paysim1) explains why: transactions detected as fraud are **cancelled**, so the balances are not updated, and the balance columns "must not be used" for fraud detection. The pattern is a result of the fraud label, not a sign that comes before it. A real-time system also cannot know the balances after a transaction before scoring it.

**Decision:** the balances after the transaction (`newbalanceOrig`, `newbalanceDest`) are treated as leakage and not used as features. The balances before the transaction are known at scoring time and are checked separately before use.

### 4. Senders almost never repeat

`nameOrig` has 6,353,307 unique values in 6,362,620 rows, so almost every sender appears once. Per-sender history features cannot work, which is the main reason the project moved to TabFormer.

## How to run

- Prepare data (in Python, from the project folder):
  ```python
  from src.data import load_raw, clean, time_split
  from src.features import build_features
  df = build_features(clean(load_raw("data/raw/card_transaction.v1.csv")))      # first 3M rows
  new = build_features(clean(load_raw("data/raw/card_transaction.v1.csv", start=3_000_000)))  # next 3M rows
  ```
- Train: see [`notebooks/03_modeling.ipynb`](notebooks/03_modeling.ipynb)
- Start API, Kafka and Redis together (Docker Desktop running): `docker compose up -d` (add `--build` after code changes), then open http://127.0.0.1:8000/docs. Without Docker: `.venv\Scripts\python -m uvicorn src.api.main:app --reload`
- Run tests: `.venv\Scripts\python -m pytest -v`
- Start Docker services (Kafka + Redis), with Docker Desktop running: `docker compose up -d`
- Start the stream (Docker Desktop running, API running, from the project folder):
  1. `docker compose up -d` (API, Kafka and Redis)
  2. `.venv\Scripts\python -m src.streaming.warmup` once, to load every card's history into Redis
  3. `.venv\Scripts\python -m src.streaming.consumer` in one terminal (waits for purchases)
  4. `.venv\Scripts\python -m src.streaming.producer` in another terminal (sends purchases; set `START` in the file)
- Open dashboard: `.venv\Scripts\python -m streamlit run dashboard/app.py`

## API

`src/api/main.py` loads `models/model.joblib` once at start-up and reads the threshold from `config/config.yaml`. `src/api/schemas.py` validates every request with Pydantic, so a wrong type returns a 422 error before reaching the model.

`POST /predict` takes one purchase's 9 features (built from the card's history; `gap_minutes` may be empty for a card's first purchase):

| Purchase | Request (shortened) | Response |
|---|---|---|
| Suspicious | abroad, new shop, 4 purchases in the last hour, 12 times the usual amount, unusual hour | `{"fraud_score": 0.9999, "is_fraud": true}` |
| Normal | usual shop and hour, usual amount, a day since the last purchase | `{"fraud_score": 0.0002, "is_fraud": false}` |

**Container.** The `Dockerfile` starts from `python:3.12-slim`, installs only the API's libraries from `requirements-api.txt` (pinned to the versions the model was trained with, so `joblib` loads it identically), copies `src`, `config` and `models`, and runs uvicorn on `0.0.0.0:8000` so it is reachable from outside the container. `.dockerignore` keeps the 2.3 GB data file, `.venv` and notebooks out of the build. Requirements are installed before the code is copied, so code changes rebuild in seconds from Docker's cache.

`tests/test_api.py` checks that `/health` answers and that the suspicious purchase scores higher than the normal one.

## Live features

At scoring time there is no table, only one purchase at a time, so `src/streaming/state.py` keeps a small "memory" per card and builds the same 9 features from it:

| Function | Job |
|---|---|
| `empty_card_memory()` | a new card's memory: shops and shop types seen, last purchase time, purchase times in the last hour, running total and count, purchases per hour of day |
| `features_from_memory(bag, purchase)` | the 9 features for one purchase, using only the card's past |
| `update_memory(bag, purchase)` | adds the purchase to the memory after scoring, and drops purchase times older than an hour |

Features are always computed **before** the memory is updated, the live version of "only use the past".

**Training-serving check:** replaying all 5,011 purchases of user 0, card 0 one by one through these functions reproduced the training features from `src/features.py` exactly for 5 features and within floating-point rounding for `amount_vs_usual` (100% with `np.isclose`). So the model receives the same inputs live as it learned from.

## Monitoring

The consumer writes every scored purchase to `predictions.db` (SQLite, one file, kept out of git): time, card, amount, score, decision, true label, five key features and the API round-trip time. The system is then monitored with plain SQL, for example:

```sql
SELECT COUNT(*) AS purchases, SUM(flagged) AS alerts,
       SUM(flagged * is_fraud) AS frauds_caught, SUM(is_fraud) AS frauds_total
FROM predictions;

SELECT SUBSTR(ts, 1, 13) AS hour, COUNT(*) AS purchases, AVG(score) AS avg_score, SUM(flagged) AS alerts
FROM predictions GROUP BY hour ORDER BY hour;
```

On a 1,000-purchase run the API answered in **10 ms on average** (the 1.1 s maximum was the first, connection-opening request).

**Replaying the stream cleanly** (memory must match the point in the stream being replayed):
1. `docker compose up -d`
2. `.venv\Scripts\python -m src.streaming.warmup` (resets every card's memory in Redis; run before every replay)
3. delete `predictions.db`
4. start the consumer, then the producer with the right `START`, and move `START` forward after sending

Sending the same purchases twice corrupts card memory: a repeated purchase looks like a known shop with no time gap, so real frauds score lower and are missed. In one such accidental replay, all three frauds of card 307-1 dropped below the threshold (0.987 → 0.929 for the purchase that was caught the first time). Production consumers avoid this by skipping transaction IDs they have already processed.

## Dashboard and live demo

`dashboard/app.py` is a Streamlit page that reads the prediction log every 3 seconds:
- headline result, purchases checked, alerts, frauds caught and average latency
- purchases and alerts per hour
- the latest alerts, and for any alert *why* it was flagged (new shop, outside the US, purchases in the last hour, amount compared with usual)
- **Try it yourself:** pick a real card, see its habits from Redis, change a purchase and send it to the FastAPI model. This is a *what-if* tool: you set values like "purchases in the last hour" yourself, while in the live stream they come from the card's memory.

Run it locally while the pipeline is running:
```
.venv\Scripts\python -m streamlit run dashboard/app.py
```

**Everything in one container.** For hosts that run a single container, `deploy/Dockerfile` puts every piece in one image and `deploy/start.sh` starts them in order: Redis, Kafka (single node), card memory loaded into Redis, FastAPI, consumer, producer, Streamlit. The code is the same as the local `docker compose` version; only the packaging differs.
- `deploy/prepare_data.py` builds the two small files the server needs (595 card memories, 50,000 purchases to replay with 62 frauds), so the 2 GB raw CSV never leaves the laptop.
- `deploy/replay.py` sends one purchase per second. When it reaches the end it resets the card memory and the log before starting again, so purchases are never counted twice (the [duplicate lesson](#monitoring)).

**Online deployment.** [fraud-check.streamlit.app](https://fraud-check.streamlit.app/) runs on three free cloud services:
- **Aiven** hosts Kafka (topic `transactions`, SASL login over SSL)
- **Redis Cloud** hosts the card memory (595 cards)
- **Streamlit Community Cloud** runs the dashboard, and starts the FastAPI model, the consumer and the producer as background threads

`src/connections.py` decides where to connect: the cloud when Streamlit's Secrets (or `USE_CLOUD=1` with `secrets/secrets.toml` on the laptop) are present, otherwise the local Docker services. Same code in both places. On every restart the card memory is reloaded and the consumer joins a fresh group from the newest message, so purchases are never counted twice. A GitHub Actions job visits the app every 6 hours so it never sleeps.

### Drift report (Evidently)

`python -m src.monitoring.drift` compares 50,000 purchases from the year before the training cut-off with 50,000 after it, and saves [`reports/drift_report.html`](reports/drift_report.html) (download and open in a browser).

| Feature | Drift score | Limit |
|---|---|---|
| amount | 0.013 | 0.1 |
| hour | 0.003 | 0.1 |
| gap_minutes | 0.017 | 0.1 |
| count_last_hour | 0.009 | 0.1 |
| amount_vs_usual | 0.011 | 0.1 |
| share_same_hour | 0.012 | 0.1 |
| outside_us | 0.004 | 0.1 |
| new_shop | 0.012 | 0.1 |
| new_shop_type | 0.018 | 0.1 |
| use_chip (not a model feature) | 0.002 | 0.1 |

**No input drifted, and that is the interesting part.** Online purchases stayed just as common after 2017, but online *fraud* fell from 66 to 1.5 per 10,000. That is **concept drift** (the link between an input and fraud changed), not **data drift** (the inputs themselves changed). A data drift check like this one cannot see it by design; it was caught in EDA by tracking the fraud rate per group over time, which is why `use_chip` was left out of the model.

## Live pipeline runs
Purchases from the 253 unseen customers after the April 2017 cut-off, replayed in time order. Before scoring, each card's memory is **warmed up** with its purchases before the cut-off, so cards do not start with an empty history (as a real bank would already know them).

| Run | Path | Purchases | Alerts | Frauds caught | Precision / recall |
|---|---|---|---|---|---|
| Direct loop | table → memory → `/predict` | 180,000 | 217 | 33 of 78 | 15% / 42% |
| Through Kafka | producer → Kafka → consumer → `/predict` | 10,000 | 15 | 3 of 9 | 20% / 33% |

Random alerts on the same volume would find about 0.1 frauds. The live results match the offline evaluation (14 to 20% precision, 31 to 38% recall), which confirms the live features, API and threshold work together. The first 20,000 purchases after the cut-off contained no fraud at all (the first fraud is in November 2017), a reminder that fraud comes in bursts.

**Services version.** The same flow now runs as separate programs: `producer.py` sends purchases into Kafka, and `consumer.py` reads them, loads the card's memory from Redis, scores the purchase through the API, and writes the memory back. Before Redis, every consumer start rebuilt memory from 2.6 million purchases (3 to 5 minutes); now memory is loaded once by `warmup.py` and the consumer starts in about 10 seconds (mostly Kafka joining the consumer group). Stopping and restarting the consumer mid-stream continued exactly from its Kafka offset with card history intact.

Lessons from these runs: opening a new HTTP connection per purchase exhausted Windows' ports after a few thousand requests (`WinError 10048`), fixed by reusing one `requests.Session`; Kafka keeps a per-reader offset (bookmark), so a consumer that restarts continues where it stopped instead of re-scoring or skipping purchases; and re-running the producer over the same range sent duplicate purchases, which corrupt card memory (a repeated purchase looks like a known shop with a negative time gap). A production consumer would skip already-seen transaction IDs to make processing idempotent.

## Results
Analysis in [`notebooks/03_modeling.ipynb`](notebooks/03_modeling.ipynb). Split by time: train on purchases before 25 April 2017 (2.4 million rows, 2,805 frauds), validate on purchases after it (600,000 rows, 616 frauds). Random guessing scores a PR-AUC of about 0.001 and finds about 1 fraud in 1,000 alerts.

Models 1 to 4 are logistic regression with `class_weight="balanced"` in a scikit-learn pipeline (scaling for numbers, one-hot encoding for categories). XGBoost is compared [further down](#per-card-history-features-and-the-final-choice).

| Model | Features | PR-AUC | Frauds in top 1,000 alerts | Precision / recall at top 1,000 |
|---|---|---|---|---|
| **4 (chosen)** | model 1 + new_shop_type, count_last_hour, amount_vs_usual, share_same_hour | **0.097** | **199** | 20% / 32% |
| 1 | amount, hour, outside_us, new_shop, gap_minutes | 0.090 | 150 | 15% / 24% |
| 2 | model 1 + use_chip + mcc | 0.075 | 142 | 14% / 23% |
| 3 | model 1 + use_chip | 0.041 | 17 | 2% / 3% |

### Adding a strong feature made the model worse

`use_chip` looked strong in EDA (online about 11 times riskier than swipe), yet adding it cut the frauds in the top 1,000 alerts from 150 to 17. Comparing the two periods showed **drift**:

<p align="center"><img src="docs/img/drift-use-chip.svg" alt="Online fraud per 10,000: 66.4 before 2017, 0 in validation and 1.5 for new people after 2017; chip and swipe rose" width="100%"></p>

| Fraud per 10,000 | Train (before Apr 2017) | Validation (after) | New people (after) |
|---|---|---|---|
| Online | 66.4 | **0.0** | **1.5** |
| Chip | 2.6 | 12.5 | 9.7 |
| Swipe | 4.3 | 9.7 | 3.4 |

The model adds up evidence, so "online" alone pushed about 84,000 innocent online purchases from the later period above real frauds and flooded the top alerts. EDA on all years together hid the change. Card use also shifted from mostly swipe (74% before 2017) to mostly chip (69% after).

A second, independent group of 253 people shows the same drop (1.5 per 10,000 after 2017), so it is a real change in the data, not chance. It is the opposite of the real-world trend after the US chip rollout, where fraud moved online, so it is likely a quirk of the simulator. `use_chip` stays out of the model.

### Test on new people

To check that model 1 was not tuned to its 252 people, it was scored on a different slice of the file without retraining: rows 3 million to 6 million, after removing user 252 (whose history crosses the slice border), keeping only purchases after the 25 April 2017 cut-off. That is 253 new people, 599,848 purchases and 459 frauds, prepared by the same `src/data.py` and `src/features.py` functions (checked to reproduce the notebook features exactly).

| | Validation (same people) | New people |
|---|---|---|
| PR-AUC | 0.090 | **0.074** |
| Frauds in top 1,000 alerts | 150 | **142** |
| Precision / recall at top 1,000 | 15% / 24% | **14% / 31%** |
| Random guessing, frauds in top 1,000 | about 1 | about 1 |

A small drop is expected on unseen people; the model generalises.

### Per-card history features and the final choice

Four more features compare each purchase with the same card's earlier purchases only (no future data): first time at this type of shop, purchases in the last hour, amount divided by the card's earlier average, and the share of earlier purchases at this hour.

<p align="center"><img src="docs/img/model-comparison.svg" alt="Frauds in the top 1,000 alerts on new people: logistic regression 9 features 177, 5 features 142, XGBoost depth 3 135, depth 6 74, random 1" width="100%"></p>

| On new people (459 frauds) | PR-AUC | Frauds in top 1,000 |
|---|---|---|
| Model 1, logistic regression, 5 features | 0.074 | 142 |
| XGBoost, default depth 6, 100 trees | 0.045 | 74 |
| XGBoost, depth 3, 5 features | 0.116 | 135 |
| **Model 4, logistic regression, 9 features** | 0.088 | **177** |

**Chosen: model 4.** It catches the most fraud in the top 1,000 alerts on unseen people, its score barely drops from validation (0.097) to new people (0.088), and its weights explain every decision. XGBoost with deep trees learned rules specific to the training people; shallower trees fixed most of that, but it still ranked fewer frauds at the very top, where investigators look.

Strongest weights (scaled features): shopping at the card's usual hour pushes the score down the most (−1.40); a new shop (+0.60) and several purchases in the last hour (+0.50) push it up.

## Progress

### Done
- [x] Project scaffold, config and folder layout
- [x] EDA on PaySim, found label leakage and non-repeating senders, dataset dropped ([details](#eda-findings-paysim-dataset-dropped))
- [x] EDA on TabFormer: cleaning, data quality, clues ([details](#eda-findings-tabformer))
- [x] Time-based split, baseline logistic regression, precision / recall / PR-AUC
- [x] Feature pipeline in `src/data.py` and `src/features.py`, checked to match the notebook exactly
- [x] Test on 253 new people from a different slice of the file
- [x] Per-card history features (new shop type, purchases in the last hour, amount against usual, usual hour)
- [x] XGBoost comparison (depth 6 and 3), drift investigation of `use_chip`, final model choice
- [x] Threshold (0.9862, about 1,000 alerts per 600,000 purchases), saved model
- [x] FastAPI app with `/health` and `/predict`, Pydantic schemas, pytest API tests

### Next
- [x] Docker set up, `docker compose up -d` runs Kafka and Redis
- [x] Live per-card memory in `src/streaming/state.py`, matching the training features
- [x] Warm-up: load each card's history before the cut-off into memory
- [x] Simple loop: 180,000 streamed purchases scored through `/predict`
- [x] Producer sends purchases into Kafka in time order (notebook)
- [x] Consumer reads Kafka, builds features, calls `/predict` (notebook)
- [x] Producer and consumer as scripts in `src/streaming/`
- [x] Card memory in Redis (`save_bag` / `load_bag`), one-time warm-up in `src/streaming/warmup.py`
- [x] Dockerfile for the API (`Dockerfile`, `requirements-api.txt`, `.dockerignore`); API, Kafka and Redis start together with `docker compose up -d`

### Then
- [x] SQLite prediction log: every scored purchase, its key features, decision and API latency (`src/monitoring/prediction_log.py`)
- [x] Evidently drift report (no data drift; the online-fraud change is concept drift)
- [x] Streamlit dashboard of live alerts
- [x] Online deployment (Aiven Kafka, Redis Cloud, Streamlit Community Cloud)
- [x] Feature tests, including live features matching training features
- [x] CI: GitHub Actions runs pytest on every push
- [x] Final README, demo GIF

### Skipped, with reasons
- LightGBM, Isolation Forest: the XGBoost comparison already showed simpler generalises better on this data
- SHAP: logistic regression weights explain each score directly
- MLflow: the results table records every model; may be added later

## Future work

- Deploy the API container on AWS (ECR + EC2 or ECS), with CloudWatch logs
- CD: build and deploy automatically when tests pass
- Retrain on more people, and retry XGBoost with more data
- Per-card "unusual weekday" and "new city" features