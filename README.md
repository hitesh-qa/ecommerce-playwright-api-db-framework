# E-commerce Test Automation Framework (Playwright + Python)

A test automation framework that checks the same behaviour at three levels: the **UI** (browser), the **API** (HTTP), and the **database** (SQL).

This is the second version of my earlier project, [ecommerce-playwright-pom-framework](https://github.com/hitesh-qa/ecommerce-playwright-pom-framework). That project covered UI tests only. In this one I kept the UI base and added API testing, SQL database validation, test markers and a self-starting test backend.

## What is in this project

25 tests in total:

- **20 UI tests** against [SauceDemo](https://www.saucedemo.com): login (6), products (7) and cart (7), written with the Page Object Model.
- **2 UI tests** against a small shop app that I built for this project (a Flask + SQLite app, described below): a homepage smoke test and the UI-to-API-to-DB test.
- **3 API tests** that check how the shop's order API handles bad input.

By marker: 7 smoke tests and 18 regression tests. The `api` and `db` markers select the tests that touch the API and the database.

## Why I built my own backend

SauceDemo is a front-end-only demo. It has no real API and no database, so there is nothing to check at the API or SQL level.

So I built a deliberately small shop app in `demo_app/` with real endpoints and real tables. That lets the framework test something real at every level, instead of faking API and database checks against a site that has neither.

The shop app:

- **Flask** serves a product page, an order form and an order confirmation page.
- **SQLite** stores `users`, `products`, `orders` and `payments`. All queries are plain parameterized SQL (`sqlite3`), with no ORM.
- **API endpoints:** `GET /api/products`, `GET /api/orders/<id>`, `POST /api/orders`.

## The main test: UI, API and database must agree

`tests/ui/demo_app/test_place_order.py` places an order through the browser (2 x Wireless Mouse) and then checks the same order three ways:

1. **UI:** the confirmation page shows the order id, status `confirmed` and the right total.
2. **API:** `GET /api/orders/<id>` returns the same status, total and quantity.
3. **Database:** a SQL query on `orders` and `payments` finds the same order, with the payment marked `paid` for the same amount.

If the UI shows one thing and the database holds another, this test fails. That kind of mismatch is exactly what a UI-only suite cannot see.

## API validation tests

`tests/api/test_order_validation.py` sends bad requests with Playwright's request API and checks both the status code and the JSON error message:

- Looking up an order that does not exist returns 404, "Order not found".
- Ordering a product that does not exist returns 404, "Product not found".
- Ordering with quantity 0 returns 400, "Quantity must be at least 1".

The zero-quantity test failed the first time I ran it, because the endpoint accepted quantity 0 and returned 201. I added server-side validation and the test now passes.

## How the framework works

- **Self-starting backend.** The root `conftest.py` has a session-wide fixture that rebuilds the database from `schema.sql` and `seed_data.sql`, starts the Flask app on port 5000, waits until it responds, and stops it when the run ends. Nothing has to be started by hand, and a fresh clone has no database file to depend on.
- **Known starting data.** The database is reset at the start of every run, so tests do not depend on leftovers from earlier runs.
- **Page Object Model.** Locators and actions live in `pages/`. Tests read as plain steps. Navigation actions wait for the page they lead to, so a test never reads a half-loaded page.
- **Failure screenshots.** When a UI test fails, a screenshot is saved to `screenshots/<test name>.png`.
- **Markers.** `smoke`, `regression`, `login`, `products`, `cart`, `api` and `db` (defined in `pytest.ini`) let you run slices of the suite.

## Project structure

```
ecommerce-playwright-api-db-framework/
├── demo_app/            Flask + SQLite shop (app.py, db.py, schema.sql, seed_data.sql, templates/)
├── pages/
│   ├── saucedemo/       Page objects for SauceDemo (base, login, home, product, cart)
│   └── demo_app/        Page objects for the shop app
├── tests/
│   ├── api/             API validation tests
│   └── ui/
│       ├── saucedemo/   20 UI tests (login, products, cart)
│       └── demo_app/    Homepage test and the UI -> API -> DB test
├── test_data/           Shared test data
├── utils/               Helper functions
├── conftest.py          Starts the shop app and resets the database
├── pytest.ini           Marker definitions
└── requirements.txt
```

## Getting started

You need Python 3 (developed on 3.14, on Windows). The SauceDemo tests also need an internet connection.

```
git clone https://github.com/hitesh-qa/ecommerce-playwright-api-db-framework.git
cd ecommerce-playwright-api-db-framework
python -m venv .venv
.venv\Scripts\Activate.ps1        # macOS / Linux: source .venv/bin/activate
pip install -r requirements.txt
playwright install chromium
```

## Running the tests

```
pytest tests/ -v                      # everything
pytest -m smoke -v                    # quick sanity checks
pytest -m regression -v               # full regression
pytest -m api -v                      # tests that call the API
pytest -m db -v                       # tests that check the database
pytest tests/ui/saucedemo -v          # SauceDemo UI tests only
pytest tests/ui/saucedemo --headed    # watch the browser
```

Port 5000 must be free, because the shop app starts there during the run.

## Roadmap (planned, not built yet)

- Logging to a file, to trace where and when a run fails.
- Dedicated database tests in `tests/db/`.
- Allure reports.
- Parallel runs with pytest-xdist. This needs a separate database per worker, because all tests currently share one SQLite file and one app on port 5000.
- Cross-browser runs (Firefox and WebKit).
- A GitHub Actions pipeline that runs the suite on every push.

## Tech stack

Python, pytest, Playwright (sync API) with pytest-playwright, Page Object Model, Flask, SQLite.
