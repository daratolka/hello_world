# Test Cases

## TC-001 — Successful login

**Preconditions:**
User has a registered account.

**Steps:**
1. Open the login page.
2. Enter a valid email.
3. Enter a valid password.
4. Click the "Log in" button.

**Expected result:**
User is successfully logged in and redirected to the main page.

---

## TC-002 — Login with incorrect password

**Preconditions:**
User has a registered account.

**Steps:**
1. Open the login page.
2. Enter a valid email.
3. Enter an incorrect password.
4. Click the "Log in" button.

**Expected result:**
An error message is displayed and the user is not logged in.

---

## TC-003 — Login with empty fields

**Steps:**
1. Open the login page.
2. Leave email and password fields empty.
3. Click the "Log in" button.

**Expected result:**
Validation messages are displayed for the required fields.

---

## TC-004 — Login with invalid email format

**Steps:**
1. Open the login page.
2. Enter an invalid email address.
3. Enter a valid password.
4. Click the "Log in" button.

**Expected result:**
An email validation message is displayed and the user is not logged in.
