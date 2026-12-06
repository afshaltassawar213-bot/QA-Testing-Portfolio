# Money Ledger – Test Cases

Project: LunchApp
Testing Type: Manual Testing

| Test Case ID | Test Scenario | Test Type | Description | Test Steps | Test Data | Expected Result |
|---|---|---|---|---|---|---|
| ML_01 | Verify Money Ledger page | Functional | Check ledger page opening | Login → Open Money Ledger | Valid User | Ledger page should open successfully |
| ML_02 | Verify outstanding payment | Functional | Check outstanding amount | Open ledger page | Existing record | Outstanding amount should display |
| ML_03 | Verify user details | UI | Check user information | Open ledger page | User record | Correct user details should display |
| ML_04 | Verify payment amount | Functional | Check payment amount | Open payment record | Rs. 1000 | Correct amount should display |
| ML_05 | Verify payment date | Functional | Check payment date | Open ledger record | Valid date | Correct date should display |
| ML_06 | Verify payment status | Functional | Check payment status | Open ledger page | Paid | Correct status should display |
| ML_07 | Verify unpaid record | Functional | Check unpaid payment | Open unpaid record | Unpaid | Unpaid status should display |
| ML_08 | Verify search functionality | Functional | Search a user | Enter user name | Ali | Matching record should display |
| ML_09 | Verify invalid search | Negative | Search unavailable user | Enter invalid name | XYZ123 | No matching record should display |
| ML_10 | Verify empty search | Negative | Search without input | Click search | Blank | Validation or default records should display |
| ML_11 | Verify Admin access | Security | Check Admin permission | Login as Admin | Admin account | Admin should access authorized records |
| ML_12 | Verify Office Boy access | Security | Check Office Boy permission | Login as Office Boy | Office Boy account | Only permitted records should be accessible |
| ML_13 | Verify total outstanding | Functional | Check total amount | Open ledger page | Multiple records | Total should match outstanding records |
| ML_14 | Verify payment history | Functional | Check previous payments | Open payment history | Existing history | Payment history should display |
| ML_15 | Verify multiple records | Functional | Check multiple users | Open ledger page | Multiple users | All authorized records should display |
| ML_16 | Verify amount format | UI | Check currency format | View payment amount | Rs. 500 | Amount should display correctly |
| ML_17 | Verify page refresh | Functional | Refresh ledger page | Press refresh | Existing records | Ledger data should load correctly |
| ML_18 | Verify pagination | Functional | Check next page | Click next page | Multiple records | Next records should display |
| ML_19 | Verify sorting | Functional | Sort ledger records | Click sorting option | Date/Amount | Records should sort correctly |
| ML_20 | Verify logout | Security | Check logout functionality | Click Logout | Logged-in user | User should be logged out successfully |
