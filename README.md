# E-commerce Test Automation Framework (Playwright + Python)

A test automation framework that checks the same behaviour at three levels: the **UI** (browser), the **API** (HTTP), and the **database** (SQL).

This is the second version of my earlier project, [ecommerce-playwright-pom-framework](https://github.com/hitesh-qa/ecommerce-playwright-pom-framework). That project covered UI tests only. In this one I kept the UI base and added API testing, SQL database validation, test markers and a self-starting test backend.

## What is in this project

25 tests in total:

- **20 UI tests** against [SauceDemo](https://www.saucedemo.com): login (6), products (7) and cart (7), written with the Page Object Model.
- **2 UI tests** against a small shop app that I built for this project (a Flask + SQLite app, described below): a homepage smoke test and the UI-to-API-to-DB test.
- **3 API tests** that check how the shop's order API handles bad input.

By marker: 7 smoke tests and 18 regression tests. The `api` and `db` markers select the tests that touch the API and the database.
