# IT3040 – Assignment 1 (Option 1)

## Playwright Automation Project

This project automates the testing of the **Chat Sinhala Transliteration** function available at:

https://www.pixelssuite.com/chat-translator

The script reads test cases from the Excel file, enters Singlish inputs into the website, captures the Sinhala output, compares it with the expected result, and updates the Excel sheet automatically.

---

# Prerequisites

Install the following software before running the project:

* Python 3.11 or Python 3.12
* Google Chrome (recommended)

---

# Project Setup

## 1. Extract the Project Folder

Download and extract the provided ZIP file to your **D:** drive.

Example:

```text
D:\test_automation
```

---

## 2. Open Command Prompt

Navigate to the project folder:

```bash
cd /d D:\test_automation
```

---

# Install Dependencies (One-Time)

Run the following commands:

```bash
pip install -U pip
pip install playwright openpyxl
playwright install
```

---

# Prepare Excel File

Open:

```text
Assignment 1 - Test cases.xlsx
```

Fill only these columns:

* TC ID
* Input length type
* Input
* Expected output

Do **not** enter values under:

* Actual output
* Status

---

# Run the Automation Script

Use the following command:

```bash
python test_automation.py --excel "test_automation/Assignment 1 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open
```

---

# Check Results

After execution:

1. Open the Excel file again
2. Verify values entered under:

* Actual output
* Status

---

# Final Excel Update

After reviewing results, manually add two new columns next to **Status**:

* Singlish input types covered
* Evidence or rationale for the input type covered

Fill them according to your assignment findings.

---

# Project Structure

```text
test_automation/
│── test_automation.py
│── Assignment 1 - Test cases.xlsx
│── README.md
```

---

# Notes

* Ensure internet connection is active before running tests.
* Do not rename required Python files.
* Keep the Excel file closed while running the script.

---

# Author

Student Registration Number: IT23649644
