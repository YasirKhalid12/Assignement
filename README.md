# Software Quality Engineering Labs

<div align="center">

**A practical Selenium WebDriver automation portfolio for Software Quality Engineering**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-4-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![Chrome](https://img.shields.io/badge/Google_Chrome-Automation-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)

</div>

---

## Student Information

| Course | Student | Roll Number | Semester | Section | Lab Instructor |
|:--|:--|:--|:--|:--|:--|
| Software Quality Engineering (SQE) | **Yasir Khalid** | `BSE-24F-652` | `5th` | `5B` | Hassan Raza |

---

## About the Repository

This repository contains hands-on browser automation labs completed using
**Python** and **Selenium WebDriver**. Each lab explores a core testing concept,
with standalone task scripts, generated screenshots, and captured console output
as execution evidence.

<div align="center">

| Lab 01 | Lab 02 | Lab 03 | Lab 04 | Lab 05 | Lab 06 | Lab 07 |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| Navigation | Element Locators | Form Elements | Alerts & Pop-ups | Wait Mechanisms | Screenshots | Validation |

</div>

---

## Lab Index

| Lab | Topic | Tasks | Documentation |
|:--:|:--|:--:|:--|
| **01** | Launch Browser & Navigate URLs | 4 | [View README](./Lab-01/README.md) |
| **02** | Locating Web Elements | 6 | [View README](./Lab-02/README.md) |
| **03** | Interacting with Form Elements | 6 | [View README](./Lab-03/README.md) |
| **04** | Handling Alerts & Pop-ups | 3 | [View README](./Lab-04/README.md) |
| **05** | Waiting Mechanisms | 3 | [View README](./Lab-05/README.md) |
| **06** | Taking Screenshots | 6 | [View README](./Lab-06/README.md) |
| **07** | Form Validation | 5 | [View README](./Lab-07/README.md) |

---

## Repository Structure

```text
Software-Quality-Engineering-Labs/
├── Lab-01/                 # Browser navigation
├── Lab-02/                 # Element locating
├── Lab-03/                 # Form interactions
├── Lab-04/                 # Alerts and pop-ups
├── Lab-05/                 # Synchronization and waits
├── Lab-06/                 # Screenshot evidence
├── Lab-07/                 # Form validation
├── common/
│   └── labkit.py           # Shared Chrome and screenshot helpers
├── docs/                   # Lab manuals and submission materials
├── requirements.txt
├── run_all.py              # Runner for all lab task scripts
└── README.md
```

Each task folder generally contains:

```text
Tasks/
└── Task-N/
    ├── main.py
    └── Output/
        ├── screenshots/
        └── results/
```

---

## Getting Started

### Prerequisites

- Python **3.10** or newer
- Google Chrome
- `pip` package manager

### Installation

Clone the repository, enter the project directory, and install dependencies:

```bash
git clone https://github.com/TalhaJaved1/Assignement.git
cd Assignement
python -m pip install -r requirements.txt
```

> Selenium Manager resolves and manages the matching ChromeDriver automatically.

---

## Running the Labs

### Run every task

```bash
python run_all.py
```

### Run one lab

```bash
python run_all.py Lab-03
```

### Run a task directly

```bash
cd Lab-03/Tasks/Task-04-Exercise-4_Checkbox_State
python main.py
```

### Watch the browser

Automation runs headless by default. Set `HEADFUL=1` to display Chrome windows:

```bash
HEADFUL=1 python run_all.py Lab-04
```

---

## Evidence and Output

- **Screenshots:** Stored under each lab's `Output/screenshots/` directory
- **Console logs:** Stored under each lab's `Output/results/` directory
- **Task runner:** Generates or overwrites evidence so it matches the latest code

The runner labels Lab 06's intentional failing-test demonstrations as expected
failures rather than normal task failures.

---

## Technologies Used

| Technology | Purpose |
|:--|:--|
| Python | Task scripts and test runner |
| Selenium 4 | Browser automation |
| Google Chrome | Browser under test |
| Selenium Manager | Automatic ChromeDriver resolution |
| Pillow | Screenshot image support |

---

## Important Notes

- Some exercises use live public websites; page content and exact element counts
  may change over time.
- Run the project from the repository root when using `run_all.py`.
- Browser output is stored within the corresponding lab folders for easy review.

<div align="center">

**Software Quality Engineering — Selenium Automation Labs**

</div>