# Day 30 – Small PR-Style Handoff

## Application
Trip Expense Splitter (Assignment 6)

## Problem
Traveller balances relied on numerical values and colours, making it difficult to understand settlement status at a glance.

## Changes Implemented
Added readable status labels to the settlement table:

- Positive balance: Gets back
- Negative balance: Owes
- Zero balance: Settled

The existing balance calculation logic remains unchanged.

## Testing

| Test Case | Result |
|---|---|
| Positive balance status | Passed |
| Negative balance status | Passed |
| Zero balance status | Passed |
| Balance reset after deleting expenses | Passed |
| Two-decimal monetary formatting | Passed |

## Remaining Limitation
Application data is stored in memory and is lost when the page is refreshed.

## Learning Outcome
Learned to prepare a clear developer handoff by documenting the problem, implemented behaviour, tested edge cases, and remaining limitations.

## Conclusion
All five manual test cases passed. No additional application code changes were required for Day 30.

This completes the 30-day frontend practice plan.