# Backend

FastAPI service for Career Finder. Setup steps are in the [main README](../../README.md).

| Method | Path | What it does |
|---|---|---|
| GET | `/health` | Shows that the service is running |
| GET | `/stats` | Returns fixed sample numbers |
| POST | `/parse` | Turns a message into a student profile |
| POST | `/recommend` | Returns the profile and the top five matches |

Both POST routes take `{"message": "I am a CS student in Riyadh looking for a COOP"}`.

## Main files in `app/`

| File | Purpose |
|---|---|
| `main.py` | API routes |
| `parser.py`, `taxonomy.py` | Read the message and match different spellings |
| `role_families.py`, `role_inference.py` | Suggest role directions |
| `opportunity_enrichment.py` | Fill in likely skills and role types for a listing |
| `rubric.py` | The weighted score used for live ranking |
| `recommender.py` | Load, filter, score and rank listings |
| `recommendation_explanation.py`, `assistant_reply.py` | Reasons and reply text |
| `build_regression_dataset.py` | Build the model training data |
| `train_fair_regression_model.py` | Train Ridge, random forest and gradient boosting |
| `train_regression_model.py` | A check that shows what happens when the answer leaks into the inputs |
| `ml_scoring.py` | Optional model score, never used for ranking |
| `scoring.py` | An earlier score, kept with its tests but not used by the API |
| `database.py` | SQLite helpers, not used yet |
