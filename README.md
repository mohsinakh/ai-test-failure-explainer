# AI Test Failure Explainer

A Playwright and pytest regression suite that explains its own failures. When a test fails, a pytest hook collects the evidence, sends it to a **Llama 3.1 model running on your machine**, and puts a short root cause and suggested fix into the HTML report.

No API key is needed, and the failure details stay on your computer.

## What an explanation looks like

This is unedited output from a recorded run in [`reports/failure_explanations.md`](reports/failure_explanations.md):

```text
tests/demo_failures/test_demo_failures.py::test_api_failure_demo_wrong_token_field_name

ROOT CAUSE: The test is expecting the token field to be named 'token' but it's actually named 'accessToken'.
LIKELY CATEGORY: Product Bug
SUGGESTED FIX: Update the test code to match the actual field name in the API response.
```

The cause and the fix are right. The category is not: this is a mistake in the test, not a product bug. Read the category as a hint. The other recorded example has the same problem.

## How it works

```text
pytest runs a test
      │ fails
      ▼
hook in conftest.py collects the context
      ├─ always:     error message and traceback
      ├─ UI tests:   page URL and visible text
      └─ API tests:  the saved HTTP response
      ▼
llm_integration/failure_explainer.py asks Ollama
      ▼
ROOT CAUSE / LIKELY CATEGORY / SUGGESTED FIX
      ├─ "AI Failure Analysis" in the HTML report
      └─ appended to reports/failure_explanations.md
```

If Ollama is not running, the model is missing, or it takes too long, the report gets a note saying so and the test run carries on.

## Run it

You need Python 3.11 (the version CI uses) or later and, for the explanations, [Ollama](https://ollama.com).

```bash
git clone https://github.com/mohsinakh/ai-test-failure-explainer.git
cd ai-test-failure-explainer
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
playwright install chromium       # downloads the browser

ollama pull llama3.1              # and keep Ollama running
```

To see the explainer at work, run the two tests that fail on purpose:

```bash
pytest -m demo_failure --html=reports/report.html --self-contained-html
```

Then open `reports/report.html`.

| Command | What it runs |
|---|---|
| `pytest -m "not demo_failure"` | The real suite |
| `pytest -m login` | One module: `login`, `dashboard` or `api` |
| `pytest` | Everything, **including the two tests that always fail** |

Each run with `--html=reports/report.html` first moves the previous report into `reports/archive/`.

### Settings

Set these in the environment or in a `.env` file.

| Variable | Default | Purpose |
|---|---|---|
| `OLLAMA_HOST` | `http://localhost:11434` | Where Ollama is running |
| `OLLAMA_MODEL` | `llama3.1` | Which model to ask |
| `OLLAMA_TIMEOUT` | `60` | Seconds to wait for an answer |

## What the suite covers

The tests run against two public practice sites, so they need an internet connection.

| Module | Target | Tests | Covers |
|---|---|---|---|
| Login | [SauceDemo](https://www.saucedemo.com) | 9 (1 skipped) | Valid and invalid logins, a locked account, logout |
| Dashboard | SauceDemo | 7 (1 skipped) | Content, prices, sorting, mobile layout, a known image bug |
| REST API | [DummyJSON](https://dummyjson.com) | 14 | Tokens, create/read/update/delete, errors, schemas, bursts of requests |
| Demo failures | Both | 2 | Wrong on purpose, to give the explainer something to explain |

The skipped tests describe features that SauceDemo does not have: password reset and user roles. The full list of designed test cases, including ones that are not automated, is in [`generated_test_cases/`](generated_test_cases).

One dashboard test checks that SauceDemo's `problem_user` really does see broken images. It is there to prove that the other checks would notice a broken page.

## Project layout

```text
conftest.py               the failure hook and report archiving
llm_integration/          the prompt and the call to Ollama
pages/                    page objects for the login and inventory pages
tests/                    login, dashboard, api and demo_failures
generated_test_cases/     designed test cases as JSON
reports/                  a recorded report and its explanations
prompts.md                the prompts used to design the test cases
ai-usage-log.md           which AI tools were used to build this, and for what
```

## Design choices

- **A local model.** Explaining one traceback is a small, well-defined job that an 8B model can do. Anyone can run the project without an account.
- **Explaining failures before classifying flaky tests.** A flaky-test classifier needs a history of runs. An explainer is useful from the first failure.
- **An explainer that cannot break the run.** Every problem with the model becomes a note in the report.

## Known limits

- The GitHub Actions run is always red. It includes the two demo failures, and there is no Ollama on the runner. Adding `-m "not demo_failure"` to the workflow would fix the first part.
- DummyJSON does not store changes, so the create, update and delete tests check the response only.
- DummyJSON has no enforced rate limit, so that test checks for safe behaviour under a burst, not for a real 429 response.
- Each failure is sent to the model separately, so a run with many failures will be slow.

## Next

- Group repeated failures across runs to spot flaky tests
- Compare dashboard screenshots
- Attach Playwright traces next to each explanation

## Background

This started as a take-home exercise about the time teams lose to regression test failures. The task did not include access to the real product, which is why it uses public demo sites.

---

[Mohsin Abbas](https://github.com/mohsinakh) · [Portfolio](https://mohsinkhan.online) · [LinkedIn](https://www.linkedin.com/in/mohsin-abbas-7252b126b)
