# Bug Report: Double Deduction During Bank Transfer

## 1. Bug Title

Bank account is debited twice after making a single transfer.

## 2. Bug Description

During a practice testing scenario, a user initiates one bank transfer, but the account is debited twice for the same transaction.

This is an example defect for learning bug-report documentation. It has not been observed in a real banking application.

## 3. Preconditions

- User has an active banking account.
- User is logged into the mobile banking application.
- User has sufficient account balance.
- A valid beneficiary account is available.

## 4. Test Data

- Transfer amount: ₦5,000
- Beneficiary: Valid test account
- Transaction PIN: Valid test PIN

*All details are fictional practice data.*

## 5. Steps to Reproduce

1. Open the mobile banking application.
2. Log into the application.
3. Navigate to the transfer section.
4. Enter a valid beneficiary account number.
5. Enter ₦5,000 as the transfer amount.
6. Confirm the transaction details.
7. Enter the correct transaction PIN.
8. Submit the transfer.
9. Check the account transaction history and balance.

## 6. Expected Result

The user's account should be debited only once for the transfer amount, together with any applicable transaction charges.

## 7. Actual Result

The user's account is debited twice for the same transfer.

## 8. Severity

Critical (proposed): A duplicate debit can cause direct financial loss to the customer.

## 9. Priority

High (proposed): The issue should be investigated urgently.

## 10. Evidence

Evidence to attach after reproducing the issue:
- Screenshot of the transfer confirmation.
- Screenshot of the two debit entries.
- Transaction reference numbers.
- Relevant application logs, if available.

## 11. Bug Status

Not yet tested or reported to a development team.

**Note:** This is a simulated bug report created for learning and portfolio practice, not a verified defect in a real banking application.
