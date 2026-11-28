# Campus Festival Registration and Financial Audit System

## 1. Problem Statement
The Campus Festival Registration and Financial Audit System is designed to manage participant registrations and calculate the financial balance of a campus festival. The system reconciles participant lists, verifies registration fee collections, records sponsorship contributions, and tracks festival expenses. It also detects duplicate registrations and calculates the final financial balance.

## 2. Objectives
- Manage multiple participant registrations.
- Maintain and reconcile participant lists.
- Calculate total registration fee collections.
- Record sponsorship contributions.
- Track festival expenses.
- Detect duplicate participant registrations.
- Validate financial records.
- Calculate the final financial balance.

## 3. Input Requirements
The system accepts the following details:

- Participant Name
- Participant ID
- Registration Fee
- Registration Status
- Sponsorship Details
- Sponsorship Contribution Amount
- Expense Category
- Expense Amount
- Total Number of Participants

## 4. Financial Calculation

The total festival income is calculated using the following components:

- **Registration Income:** Total amount collected from registered participants.
- **Sponsorship Income:** Total contributions received from sponsors.
- **Festival Expenses:** Total expenditure on event arrangements and activities.

**Total Income = Registration Fees + Sponsorship Contributions**

**Total Expenses = Sum of All Festival Expenses**

**Final Financial Balance = Total Income - Total Expenses**

## 5. Duplicate Registration Detection
The system identifies duplicate registrations by checking participant IDs and registration records.

- Verify unique participant IDs.
- Identify repeated registration entries.
- Avoid counting duplicate registrations more than once.
- Generate a list of duplicate registration records.
- Calculate registration income using valid registrations.

## 6. Financial Audit
The system performs financial reconciliation by:

- Comparing participant records with registration fee collections.
- Verifying sponsorship contributions.
- Recording all festival expenses.
- Identifying missing or duplicate financial entries.
- Calculating total income and expenditure.
- Determining the final financial balance.

## 7. Technologies Used
- Programming Language: Python
- Concepts Used:
  - Variables and Data Types
  - Conditional Statements
  - Loops
  - Lists and Dictionaries
  - Sets
  - Functions
  - Arithmetic Operations
  - Duplicate Detection
  - Data Validation
  - String Formatting

## 8. Algorithm
1. Start the program.
2. Enter the participant registration details.
3. Store participant information.
4. Check participant IDs for duplicate registrations.
5. Separate valid and duplicate registration records.
6. Calculate total registration fee collections.
7. Enter sponsorship contribution details.
8. Calculate total sponsorship income.
9. Enter festival expense details.
10. Calculate total festival expenses.
11. Reconcile participant and financial records.
12. Calculate total festival income.
13. Determine the final financial balance.
14. Display duplicate registration details.
15. Generate the final financial audit report.
16. Stop the program.

## 9. Expected Output
The program displays:
- Participant registration details.
- Valid participant list.
- Duplicate registration records.
- Total valid registrations.
- Total registration fee collections.
- Sponsorship contribution details.
- Total sponsorship income.
- Festival expense details.
- Total expenses.
- Final financial balance.
- Financial audit summary.

## 10. Conclusion
This project demonstrates how Python can be used to automate campus festival registration and financial auditing. It simplifies participant record management, detects duplicate registrations, reconciles financial transactions, and calculates the final financial balance to ensure accurate event accounting.
