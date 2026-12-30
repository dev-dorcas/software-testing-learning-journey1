# Registration Feature – Manual Test Cases

## Project Overview

**Feature:** User Registration

**Testing Type:** Manual Functional Testing

**Objective:** To verify that the registration feature accepts valid information and rejects invalid information.

**Environment:** Practice testing documentation. No live application has been tested.

---

## Test Case 1: Successful Registration

**Test Case ID:** TC001

**Scenario:** Verify that a user can register with valid information.

**Test Data:**
- Name: Daniel Rowan
- Email: daniel@gmail.com
- Password: Daniel@123
- Confirm Password: Daniel@123

**Steps:**
1. Open the application.
2. Navigate to the registration page.
3. Enter a valid name.
4. Enter a valid email address.
5. Enter a valid password.
6. Confirm the password.
7. Click Register.

**Expected Result:** The account should be created successfully, and a confirmation message should appear.

**Actual Result:** Not yet executed.

**Status:** NOT EXECUTED

---

## Test Case 2: Registration With Invalid Email

**Test Case ID:** TC002

**Scenario:** Verify that the application rejects an invalid email address.

**Test Data:**
- Name: Daniel Rowan
- Email: danielgmail.com
- Password: Daniel@123
- Confirm Password: Daniel@123

**Steps:**
1. Open the registration page.
2. Enter a valid name.
3. Enter an invalid email address.
4. Enter a valid password.
5. Confirm the password.
6. Click Register.

**Expected Result:** The application should reject the invalid email address and display an appropriate validation message. The account should not be created.

**Actual Result:** Not yet executed.

**Status:** NOT EXECUTED

---

## Test Case 3: Registration With Mismatched Passwords

**Test Case ID:** TC003

**Scenario:** Verify that the application rejects mismatched password and confirmation fields.

**Test Data:**
- Name: Daniel Rowan
- Email: daniel@gmail.com
- Password: Daniel@123
- Confirm Password: Daniel@1234

**Steps:**
1. Open the registration page.
2. Enter a valid name.
3. Enter a valid email address.
4. Enter a password.
5. Enter a different password in the confirmation field.
6. Click Register.

**Expected Result:** The application should display a message indicating that the passwords do not match. The account should not be created.

**Actual Result:** Not yet executed.

**Status:** NOT EXECUTED

---

## Testing Summary

Three manual test cases have been designed for the user registration feature.

- TC001: Successful registration.
- TC002: Invalid email validation.
- TC003: Password confirmation validation.

**Important:** These test cases have been documented but have not yet been executed against a real application.
