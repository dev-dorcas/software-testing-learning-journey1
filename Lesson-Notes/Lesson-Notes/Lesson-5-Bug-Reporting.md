# Lesson 5: Professional Bug Reporting, Severity and Priority

## 1. What is a Bug Report?

A bug report is a document that describes a problem found in an application so that developers can understand, reproduce, investigate and fix it.

## 2. Components of a Professional Bug Report

A professional bug report commonly contains:

1. Bug ID
2. Bug Title
3. Bug Description
4. Preconditions
5. Test Steps
6. Test Data
7. Expected Result
8. Actual Result
9. Severity
10. Priority
11. Evidence
12. Bug Status

## 3. What is Bug Severity?

Severity describes how seriously a defect affects an application or its users.

Common severity levels:

- **Critical:** A defect causing extremely serious impact, such as unauthorised financial transactions or a complete failure of an essential service.
- **Major:** A defect that significantly affects an important feature, such as users being unable to reset their passwords.
- **Minor:** A defect with limited impact, such as a spelling mistake that does not affect functionality.
- **Trivial:** A very small issue, such as a minor alignment problem.

Severity classifications depend on the application's requirements and actual impact.

## 4. What is Bug Priority?

Priority describes how urgently a defect should be fixed.

Common priority levels:

- **High:** Requires urgent attention.
- **Medium:** Should be fixed within a reasonable timeframe.
- **Low:** Can be addressed later.

## 5. Difference Between Severity and Priority

**Severity:** Measures how seriously a bug affects the application.

**Priority:** Measures how urgently the bug needs to be fixed.

Severity focuses on impact, while priority focuses on urgency.

The QA team and development/product team commonly agree on priority based on business needs.

## 6. Practical Bug Classification

### Scenario A: Banking application crashes during transfers

- Severity: Critical (likely).
- Priority: High.
- Reason: Customers cannot complete an important banking transaction.

### Scenario B: Spelling mistake on a shopping website

- Severity: Minor.
- Priority: Low (assuming the content is not critical).
- Reason: Customers can still browse and complete purchases.

### Scenario C: Password reset button is not working

- Severity: Major (likely).
- Priority: High.
- Reason: Users who forget their passwords cannot regain account access through the reset feature.

### Scenario D: Shopping application payment feature fails

- Severity: Major (likely).
- Priority: High.
- Reason: Customers cannot complete purchases. The classification may become critical if the failure affects all customers or causes a major business disruption.

## 7. Key Takeaway

A good QA tester should not only identify defects but also explain their impact, provide steps to reproduce them and communicate the urgency of fixing them.

**Status:** Lesson completed.

**Note:** These are personal learning notes and simulated practice scenarios, not verified defects from live applications.
