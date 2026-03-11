
# Hospital Admission Records Analysis

## Team Members
- Osama Harrab
- Lina Haddad
- Omar Khalil

## Project Overview

This project analyzes hospital admission records to identify admission patterns, patient flow trends, and useful operational insights. It is designed to give team members a clean, reproducible starting point for future analysis, visualization, and reporting. The expected output includes a structured repository, validated environment setup, and a foundation for future data analysis using pandas and matplotlib.

## Data Sources
This project uses hospital admission data files for analysis.

Data is not tracked in this repository. See the setup instructions below
for how to obtain and place the data files before running any analysis.

Expected raw data location:
`data/raw/admissions.csv`
 ---
## Setup Instructions

Clone the repository and move into the project directory:

```bash
python -m venv .venv

# Activate — choose the command for your OS:
# Mac / Linux:   
 source .venv/bin/activate
# Windows Git Bash: 
source .venv/Scripts/activate
# Windows CMD:    
.venv\Scripts\activate.bat
# Windows PowerShell:
.venv\Scripts\Activate.ps1

pip install -r requirements.txt
python test_environment.py    # should print "Environment OK"
```
## project Structure

aispire-foundations/
├── AGENTS.md
├── AGENTS.md.template
├── CHANGELOG.md
├── __pycache__
│   └── test_environment.cpython-311-pytest-9.0.2.pyc
├── README.md
├── README-template.md
├── requirements.txt
├── setup.sh
├── setup.sh.template
├── test_environment.py
└── tests
    ├── test_environment_runs.py
    ├── test_gitignore_has_venv.py
    ├── test_integration_structure.py
    ├── test_lab_structure.py
    └── test_requirements_txt.py
 --- 
 
## Contributing

- Branch naming: `setup/`, `feature/`, `fix/`
- Open a PR to `main` for all changes
- Commit messages: imperative mood, ≤ 50 characters

---

