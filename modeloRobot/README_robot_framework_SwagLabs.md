<div align="center">

# 🤖 Robot Framework — SauceDemo E-Commerce Testing

### Web Test Automation · SeleniumLibrary · End-to-End Testing

![Robot Framework](https://img.shields.io/badge/Robot_Framework-000000?style=for-the-badge&logo=robotframework&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)

*A learning project that automates a complete shopping flow in the SauceDemo practice application.*

</div>

---

## 📖 Overview

This repository contains an introductory browser automation scenario written with **Robot Framework** and **SeleniumLibrary**. It targets [SauceDemo](https://www.saucedemo.com/), a publicly available demonstration storefront used for software testing practice.

The main scenario is located in [`modeloRobot/aula1-robot/ecommerce.robot`](modeloRobot/aula1-robot/ecommerce.robot). It uses reusable, business-oriented keywords written in Portuguese to organize interactions with the application.

The repository preserves its original learning structure and historical execution artifacts. It should not be presented as a production-ready automation framework.

## 🧪 Test Coverage

The e-commerce scenario attempts the following workflow:

1. Open the SauceDemo website in **Google Chrome**.
2. Log in with the public demonstration account `standard_user`.
3. Add a backpack, a bike light, and a onesie to the cart.
4. Open the shopping cart and proceed to checkout.
5. Enter customer information and complete the order.
6. Check that the order-completion heading is visible.

**Scope:** The main suite contains one end-to-end scenario. It checks that the completion element is visible; it does not assert the exact confirmation text, item prices, totals, or inventory changes. No API or performance tests are included in the supplied project.

## 🛠️ Technology

| Tool | Purpose |
|---|---|
| **Robot Framework** | Keyword-driven test automation |
| **SeleniumLibrary** | Browser interaction and element assertions |
| **Python** | Runtime for Robot Framework |
| **Google Chrome** | Browser selected by the existing test |
| **SauceDemo** | Public practice application under test |

Historical XML reports identify **Robot Framework 6.1.1** running on **Python 3.11.5** in September 2023. These are historical environment details, not a tested dependency matrix for current releases.

## 📁 Project Structure

```text
modeloRobot/
├── aula1-robot/
│   ├── ecommerce.robot       # Main e-commerce scenario
│   ├── modelo.robot          # Separate introductory browser exercise
│   ├── teste.robot           # Empty placeholder
│   ├── output.xml            # Historical execution result
│   ├── log.html              # Historical execution log
│   ├── report.html           # Historical execution report
│   └── selenium-screenshot-*.png
├── results/                  # Additional historical reports
├── output.xml
├── log.html
└── report.html
```

Reports and screenshots are generated artifacts; they should eventually be excluded from normal source-control commits or stored as deliberate CI artifacts.

## 🚀 Local Setup (Windows)

Prerequisites:

- Python installed and available through the `py` launcher
- Google Chrome installed
- Git, if cloning the repository

Clone and enter the project directory in PowerShell:

```powershell
git clone https://github.com/bonnamainmichelle/robot-framework-SwagLabs.git
cd robot-framework-SwagLabs
```

Create and activate a virtual environment:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install the required testing libraries:

```powershell
python -m pip install --upgrade pip
python -m pip install robotframework robotframework-seleniumlibrary
```

> Dependency versions are not pinned in the original repository. The commands above describe the required libraries but have **not** been verified against the uploaded test files on a current Python/browser installation.

## ▶️ Running the Main Test

The intended command for the main scenario is:

```powershell
python -m robot --outputdir results modeloRobot/aula1-robot/ecommerce.robot
```

**Important:** In the supplied archive, `ecommerce.robot` begins with the literal line `Código de teste:` and uses `** Settings **`-style headers rather than standard Robot Framework `*** Settings ***` syntax. The source must be corrected before the command above can be expected to run. The command is included as the target workflow, **not as a currently verified working command**.

After a successful run, Robot Framework normally creates these files in the configured output directory:

- `results/report.html` — summary of executed tests
- `results/log.html` — keyword execution details and failures
- `results/output.xml` — machine-readable results

Open the HTML reports locally in your browser. Avoid publishing logs or screenshots that could contain private information.

## 📊 Historical Test Evidence

The uploaded archive contains a September 23, 2023 `output.xml` report indicating:

| Metric | Recorded result |
|---|---|
| Suite | Ecommerce |
| Tests | 1 |
| Passed | 1 |
| Failed | 0 |

This is a historical record only. It does not establish that the scenario passes in the current SauceDemo interface, browser, or dependency versions.

## 🔍 Known Limitations & Next Improvements

- Correct the Robot Framework section headers and remove the non-Robot preface from the source files.
- Replace fixed `Sleep` delays with condition-based waits.
- Ensure browser cleanup runs even after a failure, ideally using a test or suite teardown.
- Check the exact order confirmation message, not only whether its element is visible.
- Separate business keywords, test data, locators, and test cases as the suite grows.
- Add negative scenarios and more meaningful cart/checkout assertions.
- Pin and verify dependency versions before introducing automated CI execution.
- Remove or exclude generated output, logs, and screenshots from ordinary commits.
- Review the unrelated introductory `modelo.robot` example before including it in the main test suite.

## 🔐 Test Data & Responsible Use

This project uses the public demonstration account provided by SauceDemo. Do not replace it with real customer credentials or production data. Run automated browser tests only against systems where testing is permitted.

## 👩‍💻 Author

**[Michelle Bonnamain](https://github.com/bonnamainmichelle)** — QA Automation Engineer

---

<div align="center">

*Reliable automation starts with clear scenarios, meaningful assertions, and reproducible evidence.*

</div>
