# Lesson 3: Manual Testing Fundamentals

## 1. What is a Test Scenario?

A test scenario is a high-level description of a functionality or feature that needs to be tested.

Example: Verify that a user can successfully register an account.

## 2. What is a Test Case?

A test case is a set of detailed instructions used to verify whether a particular feature works as expected.

A test case usually contains:
- Test Case ID
- Test scenario
- Preconditions
- Test data
- Test steps
- Expected result
- Actual result
- Test status

## 3. What is Test Data?

Test data is the information used to carry out a test.

Examples:
- Valid email address: daniel@gmail.com
- Invalid email address: danielgmail.com
- Password: Daniel@123

These are fictional examples for practice.

## 4. Expected Result vs Actual Result

**Expected Result:** What should happen when a test is performed.

**Actual Result:** What really happens after executing the test.

If the actual result does not match the expected result, the test should be marked as FAILED.

## 5. Test Execution

Test execution is the process of carrying out test cases, observing application behaviour and recording the actual results.

## 6. Test Case Statuses

- **PASS:** The actual result matches the expected result.
- **FAIL:** The actual result does not match the expected result.
- **BLOCKED:** The test cannot be carried out because something prevents it.
- **NOT EXECUTED:** The test has not yet been performed.

## 7. Sample Registration Test Case

**Test Case ID:** TC001

**Test Scenario:** Verify successful account registration.

**Precondition:** The user does not already have an account.

**Test Data:**
- Name: Daniel Rowan
- Email: daniel@gmail.com
- Password: Daniel@123
- Confirm Password: Daniel@123

**Test Steps:**
1. Open the application.
2. Navigate to the registration page.
3. Enter a valid name.
4. Enter a valid email address.
5. Enter a valid password.
6. Enter the same password in the confirmation field.
7. Click the Register button.

**Expected Result:** The account should be created successfully and a confirmation message should be displayed.

**Actual Result:** To be recorded after executing the test.

**Status:** NOT EXECUTED.

## Key Takeaway

A good test case should be clear, detailed and repeatable. It should contain sufficient information for another tester to carry out the same test and understand the expected outcome.

**Status:** Lesson completed.

**Note:** These are personal learning notes and practice exercises.
