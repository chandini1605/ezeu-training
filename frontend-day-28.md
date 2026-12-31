# Day 28 – Regression Testing

## Application
Trip Expense Splitter (Assignment 6)

## Objective
Verify that recent changes have not broken existing functionality.

## Test Results

| Test Case | Result |
|---|---|
| Normal expense splitting | Passed |
| Empty expense state | Passed |
| Invalid input validation | Passed |
| Duplicate traveller names | Passed |
| Payer filtering and application reset | Passed |

## Issue Identified
Assignment 6 displayed the Assignment 1 name in the browser tab and npm package configuration.

## Fix Implemented
- Updated the browser title in index.html.
- Corrected the package name in package.json.
- Synchronized package-lock.json.

## Learning Outcome
Understood how regression testing helps identify unintended issues and verify existing functionality.

## Result
All five regression tests passed, and the application naming issue was corrected.