# Test Automation

This project contains automated tests using Python.

## Structure
- `test_automation.py`: Main test automation script.

## Requirements
- Python 3.7+
- (Optional) Playwright for Python if browser automation is needed

## Setup
1. (Optional) Install Playwright for Python:
   ```bash
* pip install -U pip
* pip install playwright openpyxl
* playwright install  ```

2. Run the test script:
   ```bash
python test_automation.py --excel "test_automation/ Assignment 1 - Test cases - playwright.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open   ```

## Notes
- Update this README with more details as your project grows.
