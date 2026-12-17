<a name="top"></a>
<h1 align="center">MediCare AI</h1>

<p align="center">
  See how a Flask symptom checker ranks possible conditions using eight inputs and a random forest.
</p>

<p align="center">
  <a href="https://github.com/AradhyaMalaviya/MED-AI/actions/workflows/ci.yml"><img src="https://github.com/AradhyaMalaviya/MED-AI/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI on main"></a>
  <img src="https://img.shields.io/badge/Python-3.11-4752a5?logo=python&amp;logoColor=white" alt="Python 3.11">
  <img src="https://img.shields.io/badge/Flask-3.1-087e80?logo=flask&amp;logoColor=white" alt="Flask 3.1">
  <img src="https://img.shields.io/badge/scikit--learn-1.8-4752a5?logo=scikitlearn&amp;logoColor=white" alt="scikit-learn 1.8">
</p>

<p align="center">
  <a href="#quick-start"><strong>Run locally</strong></a> &nbsp;·&nbsp;
  <a href="#try-the-api">Try the API</a> &nbsp;·&nbsp;
  <a href="#how-it-works">How it works</a> &nbsp;·&nbsp;
  <a href="#model-and-data">Model &amp; data</a> &nbsp;·&nbsp;
  <a href="#development">Development</a>
</p>

> [!CAUTION]
> **Educational demo only.** Use fictional data. This project has no clinical validation. Do not rely on its predictions, risk labels or medicine suggestions to make health decisions.

## One example, three outputs

<picture>
  <source media="(max-width: 650px)" srcset="docs/images/prediction-example-mobile.svg">
  <img src="docs/images/prediction-example.svg" width="100%" alt="Fictional example with age 60, female, fever, cough, fatigue, no breathing difficulty, and normal blood pressure and cholesterol. Other scores 66%, Osteoporosis 17%, Diabetes 14%, Bronchitis 1% and Hypertension 1%.">
</picture>

| What you see | Where it comes from | In this example |
| --- | --- | --- |
| Top five labels | A random forest scores nine categories. | `Other` leads with **66%**. |
| Risk label | Python checks symptom count, age and blood pressure. | The rule returns `medium`. |
| Medicines and advice | Flask looks up the top label in a [JSON file][medicine]. | `Other` gives general guidance. |

<details>
<summary><strong>If you change the age from 60 to 61, which result changes?</strong></summary>

The **risk label** changes from `medium` to `high`. The five model scores stay the same for this example, so the lookup also stays the same.

With three symptoms and normal blood pressure, the [Python rule][backend] checks whether the age is **over 60**. The random forest learns its own thresholds from data, so it can give the same scores on both sides of that cutoff.

</details>

<details>
<summary><strong>Why do the five scores add up to 99%?</strong></summary>

The API shows only five of nine categories. A sixth category also scored 1% here. Tied labels can appear in a different order. The percentages describe the model’s ranking and cannot tell you a person’s actual chance of having a condition.

</details>

## Quick start

Use Git to clone the project and enter the [application folder][app]. The repository includes the trained model.

```sh
git clone https://github.com/AradhyaMalaviya/MED-AI.git
cd "MED-AI/Personalized Healthcare & Medicine Recommendation System (Data ScienceML based)"
cd medicare/medicare
```

**Start the app with Docker Compose** or expand the Python instructions for your system.

```sh
docker compose up --build
```

<details>
<summary><strong>Without Docker · Windows PowerShell</strong></summary>

Install Python 3.11 and run these commands in the same folder.

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py
```

</details>

<details>
<summary><strong>Without Docker · macOS or Linux</strong></summary>

```sh
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

</details>

**Reproduce the example**

1. Open [the web app](http://localhost:5000) and select **Start Diagnosis**.
2. Select **Fever**, **Cough** and **Fatigue**. Set the age to **60** and leave the other fields at their defaults.
3. Keep **Random Forest** selected and click **Analyze & Diagnose**. Compare the result with the [example above](#one-example-three-outputs).

> [!TIP]
> If the page says **Demo Mode**, JavaScript has generated a simulated result after an API error. Check [server health](http://localhost:5000/health) and [send a request directly](#try-the-api) to verify the backend.

<details>
<summary><strong>Preview the web screens or explore the mobile prototype</strong></summary>

**Web app screenshots** · [Symptom form][form-shot] · [Model selector][selector-shot]

The web app sends the form to Flask. The selector shows three options. The backend currently runs Random Forest for every request.

**Mobile prototype** · Open [Prototype/medicare-ai-mobile-app-prototype.html][prototype] from your local clone in a browser. Try the three-step form, history dashboard and simulated clinic booking. The prototype runs its own JavaScript simulation and saves history in browser storage. It works without Flask.

</details>

## Try the API

Keep the server running. In a second terminal, use curl or expand the PowerShell version below.

```sh
curl -sS http://localhost:5000/predict \
  -H 'Content-Type: application/json' \
  -d '{
    "age": 60, "gender": 0,
    "fever": 1, "cough": 1, "fatigue": 1, "breathing": 0,
    "bloodPressure": 1, "cholesterol": 1
  }'
```

<details>
<summary><strong>Run the same request in PowerShell</strong></summary>

```powershell
$body = @{
    age = 60
    gender = 0
    fever = 1
    cough = 1
    fatigue = 1
    breathing = 0
    bloodPressure = 1
    cholesterol = 1
} | ConvertTo-Json

Invoke-RestMethod -Uri 'http://localhost:5000/predict' `
    -Method Post -ContentType 'application/json' -Body $body
```

</details>

**Expected response** (selected fields)

```json
{
  "success": true,
  "disease": "Other",
  "confidence": 66.0,
  "risk": "medium",
  "model_used": "rf"
}
```

The response also includes `top5`, `medicines`, `advice` and `timestamp`.

<details>
<summary><strong>All eight fields and their accepted values</strong></summary>

Send all eight fields as integers. Use the exact spelling shown below.

| Field | Values |
| --- | --- |
| `age` | 0–120 in the API. The web form starts at 1. |
| `gender` | The API accepts `0` for female and `1` for male. |
| `fever`, `cough`, `fatigue`, `breathing` | `0` for absent or `1` for present. `breathing` means difficulty breathing. |
| `bloodPressure`, `cholesterol` | `0` for low, `1` for normal or `2` for high. These are category codes. |

Try setting `age` to `-1`. Flask returns HTTP `400` with the failed check in `details` before calling the model.

</details>

<details>
<summary><strong>Endpoints, health checks and errors</strong></summary>

| Request | What to expect |
| --- | --- |
| `POST /predict` | `200` with results, `400` for invalid fields or `500` if prediction fails. |
| [`GET /health`](http://localhost:5000/health) | `503` when the model or encoder is missing. Check `medicine_db_loaded` separately because the app can fall back to generic text. |
| [`GET /models`](http://localhost:5000/models) | Lists model options and the number of classes. Check `model_used` in the prediction response to see which model ran. |
| [`GET /metrics`](http://localhost:5000/metrics) | Prometheus-formatted counts and average request time for the worker that handled the request. |

[API reference][api] · [Flask routes][backend] · [Frontend request code][frontend]

</details>

## How it works

```mermaid
flowchart TD
    Form["Browser form"] -->|POST /predict| Check{"All eight inputs valid?"}
    Check -->|No| Error["400 · Validation error"]
    Check -->|Yes| Row["Create one pandas row"]
    Check -->|Yes| Rules["Calculate the risk label"]
    Row --> Model["Preprocess and score nine classes"]
    Model --> Rank["Rank the top five"]
    Rank -->|Top label| Lookup["Look up the JSON entry"]
    Rank --> Result["Return one JSON response"]
    Lookup --> Result
    Rules --> Result
```

At startup, each [Flask worker][backend] loads the saved pipeline, label encoder and medicine information. Each request reuses those objects. The web API processes inputs in memory. It logs the predicted label and score but keeps no patient history database.

<details>
<summary><strong>Follow the files from training to the browser</strong></summary>

| File | What it does |
| --- | --- |
| [`Cleaned_Dataset.csv`][csv] | Supplies the training examples. |
| [`train_model.py`][training] | Splits the data, fits the pipeline and saves two files. |
| `best_model.pkl` | Stores preprocessing and the 100-tree classifier together. |
| `disease_encoder.pkl` | Maps numeric predictions back to readable category names. |
| [`medicine_db.json`][medicine] | Maps category names to fixed lists of medicines and advice. |
| [`app.py`][backend] | Validates inputs, runs predictions and builds the response. |
| [`index.html`][template] and [`main.js`][frontend] | Collect the inputs and display the results. |

</details>

## Model and data

The [training script][training] keeps eight named conditions and groups the rest under **Other**. This broad category covers **250 of 349 rows** in the [dataset][csv].

<details>
<summary><strong>How well does the model perform compared with always guessing Other?</strong></summary>

The included model trained on 279 rows. The table compares both approaches on the 70 test rows from the same 80/20 split (`random_state=42`).

| Method | Correct on the same 70 rows | Accuracy |
| --- | ---: | ---: |
| Always predict `Other` | 47 | 67.14% |
| Random forest | 48 | 68.57% |

The model got **one more row right** than the simple baseline. The test set includes just one diabetes example and no hypertension examples. Testing on more examples of each condition would give a clearer picture of the model’s performance.

</details>

<details>
<summary><strong>Which categories and preprocessing steps does training use?</strong></summary>

The labels are Asthma, Bronchitis, Diabetes, Hypertension, Influenza, Migraine, Osteoporosis, Stroke and Other.

The pipeline fills in missing numeric values with the training median and scales them. It encodes categorical values as numbers. The outcome and risk columns stay out of the model inputs.

To experiment, run `python train_model.py` in a separate copy of the [application folder][app] with the Python dependencies installed. This overwrites both model files. Restart Flask to load them.

</details>

## Development

The [GitHub Actions workflow][workflow] checks code with Ruff and runs pytest on pushes and pull requests to `main`. Once both checks pass, the workflow builds the Docker image.

<details>
<summary><strong>Run the tests and contribute</strong></summary>

Run these checks in the application folder with your virtual environment active. On Windows, you can use `.\.venv\Scripts\python.exe` in place of `python`.

```sh
python -m pip install -r requirements-dev.txt
python -m ruff check .
python -m pytest --cov-fail-under=80
```

The [59 tests][tests] cover validation, risk rules, prediction responses, web routes and monitoring. The [coverage report][quality] shows that the tests exercised **86.64% of the measured code**. CI requires at least 80%.

For a change, create a branch, add a test for the behaviour you changed and open a pull request with the steps to verify it.

</details>

<details>
<summary><strong>Configure Flask, Docker and monitoring</strong></summary>

[`config.py`][config] reads environment variables and an optional `.env` file. The defaults work for a local demo.

| Setting | Default or behaviour |
| --- | --- |
| `HOST`, `PORT`, `DEBUG` | `0.0.0.0`, `5000`, `false` |
| `MODEL_PATH`, `ENCODER_PATH` | `best_model.pkl`, `disease_encoder.pkl` |
| `MEDICINE_DB_PATH` | `medicine_db.json` |
| `ALLOWED_ORIGINS` | `*` allows any browser origin. |
| `LOG_LEVEL`, `ENABLE_METRICS` | `INFO`, `true` |
| `SENTRY_DSN` | Empty by default. Error reporting also requires the optional Sentry SDK. |

[Docker Compose][compose] starts [Gunicorn][docker] with two workers and two threads per worker. It checks `/health` every 30 seconds. Run `docker compose down` to stop and remove the container.

The API has no login. Keep the demo local and use fictional examples.

</details>

<details>
<summary><strong>Roadmap</strong></summary>

- Evaluate each class on more representative data.
- Match the model selector to the models the backend actually serves.
- Move editable reference information into a database.
- Explore entering symptoms in plain language.
- Add authentication, rate limits and privacy controls before deploying to the cloud.

</details>

---

[MIT license](https://opensource.org/license/mit) · [Report an issue](https://github.com/AradhyaMalaviya/MED-AI/issues) · [Back to top](#top)

[app]: ./Personalized%20Healthcare%20%26%20Medicine%20Recommendation%20System%20%28Data%20ScienceML%20based%29/medicare/medicare/
[backend]: ./Personalized%20Healthcare%20%26%20Medicine%20Recommendation%20System%20%28Data%20ScienceML%20based%29/medicare/medicare/app.py
[frontend]: ./Personalized%20Healthcare%20%26%20Medicine%20Recommendation%20System%20%28Data%20ScienceML%20based%29/medicare/medicare/static/js/main.js
[template]: ./Personalized%20Healthcare%20%26%20Medicine%20Recommendation%20System%20%28Data%20ScienceML%20based%29/medicare/medicare/templates/index.html
[training]: ./Personalized%20Healthcare%20%26%20Medicine%20Recommendation%20System%20%28Data%20ScienceML%20based%29/medicare/medicare/train_model.py
[csv]: ./Personalized%20Healthcare%20%26%20Medicine%20Recommendation%20System%20%28Data%20ScienceML%20based%29/medicare/medicare/Cleaned_Dataset.csv
[medicine]: ./Personalized%20Healthcare%20%26%20Medicine%20Recommendation%20System%20%28Data%20ScienceML%20based%29/medicare/medicare/medicine_db.json
[tests]: ./Personalized%20Healthcare%20%26%20Medicine%20Recommendation%20System%20%28Data%20ScienceML%20based%29/medicare/medicare/tests/
[config]: ./Personalized%20Healthcare%20%26%20Medicine%20Recommendation%20System%20%28Data%20ScienceML%20based%29/medicare/medicare/config.py
[compose]: ./Personalized%20Healthcare%20%26%20Medicine%20Recommendation%20System%20%28Data%20ScienceML%20based%29/medicare/medicare/docker-compose.yml
[docker]: ./Personalized%20Healthcare%20%26%20Medicine%20Recommendation%20System%20%28Data%20ScienceML%20based%29/medicare/medicare/Dockerfile
[workflow]: ./.github/workflows/ci.yml
[quality]: ./docs/quality_gates.md
[api]: ./docs/api.md
[prototype]: ./Prototype/medicare-ai-mobile-app-prototype.html
[form-shot]: ./documentations/WhatsApp%20Image%202026-07-23%20at%209.54.40%20PM.jpeg
[selector-shot]: ./documentations/WhatsApp%20Image%202026-07-23%20at%209.55.03%20PM.jpeg
