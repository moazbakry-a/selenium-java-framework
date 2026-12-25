# Selenium Java Framework

[![Selenium Tests](../../actions/workflows/selenium.yml/badge.svg)](../../actions/workflows/selenium.yml)

A small UI test automation framework in Java, using Selenium WebDriver and TestNG. It tests the login page of the public practice site [the-internet.herokuapp.com](https://the-internet.herokuapp.com/login).

## What it shows

- **Page Object Model:** `BasePage`, `LoginPage` and `SecurePage`
- **Explicit waits** in one place, in the base page
- **Data-driven tests** with a TestNG `DataProvider`
- **Screenshot on failure**, saved to `target/screenshots/`
- **GitHub Actions:** tests run headless on every push and pull request to `main`, and reports are uploaded as artifacts

## Test cases

| Case | Expected result |
|---|---|
| Valid username and password | Secure area opens with a success message |
| Username with a different letter case | "Your username is invalid!" |
| Password with a different letter case | "Your password is invalid!" |

The credentials in the tests are the demo login published on the practice site itself.

## Run it locally

You need Java 21, Maven and Google Chrome.

```bash
mvn test
```

Reports are written to `target/surefire-reports/`. The browser and base URL are set in `Config.java`.

## Structure

```
src/test/java/com/moazbakry/automation/
├── Config.java        browser, base URL, timeout
├── BaseTest.java      driver setup, teardown, screenshots
├── BasePage.java      shared wait helpers
├── LoginPage.java
├── SecurePage.java
└── LoginTest.java     data-driven login tests
```
