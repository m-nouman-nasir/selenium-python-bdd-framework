# Selenium BDD Framework with Page Object Model (Python)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat&logo=selenium&logoColor=white)
![Behave](https://img.shields.io/badge/Behave_BDD-23D96C?style=flat&logo=cucumber&logoColor=white)
![Allure](https://img.shields.io/badge/Allure_Report-FF7F50?style=flat)

UI test automation framework for the [DemoQA](https://demoqa.com/) practice site, built with **Selenium WebDriver**, **Python**, **Behave (BDD)** and the **Page Object Model**, with **Allure** reports.

## ✨ Features

- **BDD with Gherkin:** scenarios in plain-English `.feature` files that business and QA can both read
- **Page Object Model:** locators and page actions live in page classes, separate from the step definitions
- **Config-driven runs:** browser (Chrome or Edge) and base URL are set in `configurations/config.ini`
- **Behave hooks:** `environment.py` opens a fresh browser before each scenario and closes it after
- **Tags:** run a subset of scenarios with tags such as `@Test`
- **Allure reporting:** step-by-step HTML report of every run

## 🧪 What is covered

| Feature file | DemoQA section |
|---|---|
| `Elements.feature` | Elements |
| `Element_Attributes.feature` | Text Box form (fill and verify submitted data) |
| `Forms.feature` | Forms |
| `Alerts.feature` | Alerts, Frame & Windows |
| `Widgets.feature` | Widgets |
| `Interactions.feature` | Interactions |
| `Books.feature` | Book Store Application |
| `Common.feature` | Home page navigation |

## 🛠️ Tech stack

Python · Selenium WebDriver · Behave · webdriver-manager · Allure · Git

## 📁 Project structure

```
selenium-python-bdd-framework/
├── Features/            # Gherkin .feature files and page objects
├── Steps/               # Step definitions
├── configurations/
│   └── config.ini       # browser and base URL
├── utilities/
│   └── ConfigReader.py  # reads config.ini
├── environment.py       # Behave hooks: start and quit the browser
└── requirements.txt
```

## 🚀 Getting started

```bash
git clone https://github.com/noumannasir63/selenium-python-bdd-framework.git
cd selenium-python-bdd-framework
pip install -r requirements.txt
```

Set the browser in `configurations/config.ini`:

```ini
[basic info]
browser=chrome
url=https://demoqa.com/
```

## ▶️ Running the tests

```bash
# run all scenarios
behave Features

# run only tagged scenarios
behave Features --tags=@Test

# run with Allure results, then open the report (needs the Allure CLI)
behave Features -f allure_behave.formatter:AllureFormatter -o allure-results
allure serve allure-results
```

## 👤 Author

**Muhammad Nouman Nasir** — Senior QA Engineer · QA Automation · SDET
[LinkedIn](https://www.linkedin.com/in/muhammad-nouman-nasir) · [Portfolio](https://m-nouman-nasir.github.io)
