# Career Finder

Career Finder helps computing students in Saudi Arabia find COOP and internship programs. A student describes themselves in plain English. The app picks out their major, city, skills and preferences, then returns the five best matches with a score and the reasons behind it.

This was a university team project. It runs on your own machine and needs no paid API or language model.

![Chat page with a parsed student profile and five ranked matches](docs/screenshots/chat.png)

![An open match card with the reasons, missing skills and a link to the posting](docs/screenshots/match-detail.png)

| Home | How it works |
|---|---|
| ![Home page](docs/screenshots/home.png) | ![Methodology page](docs/screenshots/methodology.png) |

The student in the screenshots is made up. The listings come from the project's dataset.

## Features

- **Chat page.** Write a normal message and add details over several turns.
- **Message parser.** Finds major, city, skills, program type, work mode and preferred roles.
- **Scored matches.** Each result has a 0–100 score, reasons, matched skills and missing skills.
- **Terminal app.** The same recommendations from the command line, with commands such as `/details 1`, `/open 1` and `/undo`.
- **Clear errors.** If the backend is down, the chat says so. The sample cards shown before a search are marked "Example".

## How recommendations work

1. **Parse.** Rules and word lists turn the message into a profile. There is no language model.
2. **Filter.** Listings are narrowed by source link, major and program type. A filter that would remove everything is skipped.
3. **Score.** Each listing gets a weighted score, set in [`rubric.py`](career-finder-ai/backend/app/rubric.py):

   | Part | Weight |
   |---|---:|
   | Major | 35% |
   | Skills | 20% |
   | Role or interest | 15% |
   | City | 10% |
   | Program type | 10% |
   | Work mode | 5% |
   | Source check | 3% |
   | Interview preference | 2% |

4. **Rank.** The five highest scores are returned.

A score shows how well a listing fits the profile. It is not a chance of being accepted.

### Where machine learning fits

Machine learning does **not** decide the ranking. We trained Ridge, random forest and gradient boosting models to predict the weighted score from the profile and listing. Gradient boosting did best on 10 test profiles kept out of training:

| Model | Average error (points out of 100) | R² |
|---|---:|---:|
| Gradient boosting | 5.8 | 0.65 |
| Random forest | 7.4 | 0.45 |
| Ridge | 10.3 | 0.01 |

The model learned from 48 made-up profiles, and its target was our own score, not real student outcomes. On average, its top five overlapped with the live top five by only 36%, so we kept the weighted score. The model's score can be added next to each result for comparison. See the [metrics](career-finder-ai/docs/reports/model_metrics_summary.md) and the [comparison](career-finder-ai/docs/reports/rubric_vs_ml_comparison.md).

## Data

The dataset has 173 listings from 160 companies and organisations. We collected them for a university course from company and government career pages and from LinkedIn, and each keeps its source link. About 100 of the links point to LinkedIn.

The listings are a snapshot from 2026 and may be out of date, so check the source before applying. No licence is recorded for the listing data. The MIT licence covers the code only.

## Built with

- **Backend:** Python, FastAPI, pandas, scikit-learn
- **Frontend:** Next.js 16, React 19, TypeScript, Tailwind CSS, shadcn/ui
- **Tests:** pytest, Playwright

## Run it

You need Python 3.10 or newer and a current Node.js LTS version.

**Backend**

```bash
cd career-finder-ai
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r backend/requirements.txt
python -m uvicorn app.main:app --port 8000 --app-dir backend
```

The API docs open at <http://127.0.0.1:8000/docs>.

**Frontend**, in a second terminal:

```bash
cd career-finder-ai/frontend
npm install
npm run dev
```

Open <http://localhost:3000>.

**Terminal app**, with the backend running:

```bash
cd career-finder-ai
python scripts/careerfinder_cli.py
```

**Optional model score.** Trained models are not stored in the repo. From `career-finder-ai/backend`, run `python -m app.train_fair_regression_model`. Then start the backend with `CAREERFINDER_ENABLE_ML_SCORE=true`. The ranking stays the same.

## Tests

```bash
cd career-finder-ai
python -m pytest tests
```

For the browser tests, run `npx playwright install chromium` once in `frontend`, then `npm run test:e2e`.

## Folders

```text
career-finder-ai/
  backend/app/     API, parser, scoring and model training
  frontend/        Next.js web app
  data/processed/  Listings, training data and model results
  docs/reports/    Model results
  scripts/         Terminal app and helper scripts
  tests/           Backend tests
docs/screenshots/  Images used here
```

## Not finished

- The search, dashboard and model pages are only page layouts.
- Login and sign-up are screens only. No account is created.
- The chat accepts a CV file but does not read it.
- `/stats` returns fixed sample numbers.
- The SQL files in `database/` are a draft. The app reads the listings from a spreadsheet.

## Team

Built by a university student team. Fahad Al-Bassam built the frontend and made 20 of the 25 commits in the finished version, including work on the backend, data and tests.

## Licence

The code is under the [MIT licence](career-finder-ai/LICENSE).
