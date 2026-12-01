# Registration test suite

**Application:** Hypothetical registration form (test design exercise)  
**Execution:** Not run

## Assumed requirements

- Username, email, password and confirmation password are required.
- Username and email must be unique.
- Email must have a valid format.
- Password must contain at least eight characters; confirmation must match.
- Successful registration creates an account and redirects to a confirmation, login or account page.

These assumptions are not verified requirements of a live application. The cases demonstrate positive, negative and three-point boundary value testing (7, 8 and 9 characters). Unique data must be reset or varied for execution.

## TC-REG-001 — Verify registration with valid data

**Test type:** Positive

**Preconditions:** Registration page is open; user is logged out. Username and email are not registered.

**Test data:** Username `testUser`; email `testEmail8287@example.com`; password `testPass910`; confirmation `testPass910`. Use a fresh unique username/email or reset test data between cases.

### Steps

1. Enter the specified username.
2. Enter the specified email.
3. Enter the specified password.
4. Enter the specified confirmation password.
5. Click Register.

### Expected result

- Registration succeeds and a new account is created.
- User is redirected to the confirmation, login or account page specified by the application.

**Actual result:** —  
**Status:** Not run

---

## TC-REG-002 — Verify registration is rejected when all mandatory fields are blank

**Test type:** Negative

**Preconditions:** Registration page is open; user is logged out.

**Test data:** All fields blank.

### Steps

1. Leave all required fields blank.
2. Click Register.

### Expected result

- Registration does not complete; user remains on the registration page.
- Validation messages identify the required fields.

**Actual result:** —  
**Status:** Not run

---

## TC-REG-003 — Verify registration is rejected with an invalid email format

**Test type:** Negative

**Preconditions:** Registration page is open; user is logged out. Username is not registered.

**Test data:** Username `testUser`; email `testEmail8287example.com`; password `testPass910`; confirmation `testPass910`. Use a fresh unique username/email or reset test data between cases.

### Steps

1. Enter the specified username.
2. Enter the specified email.
3. Enter the specified password.
4. Enter the specified confirmation password.
5. Click Register.

### Expected result

- Registration does not complete; user remains on the registration page.
- A validation message indicates that the email format is invalid.

**Actual result:** —  
**Status:** Not run

---

## TC-REG-004 — Verify registration is rejected with a seven-character password

**Test type:** Negative / Boundary

**Preconditions:** Registration page is open; user is logged out. Username and email are not registered.

**Test data:** Username `testUser`; email `testEmail8287@example.com`; password `testPas`; confirmation `testPas`. Use a fresh unique username/email or reset test data between cases.

### Steps

1. Enter the specified username.
2. Enter the specified email.
3. Enter the specified password.
4. Enter the specified confirmation password.
5. Click Register.

### Expected result

- Registration does not complete; user remains on the registration page.
- A validation message indicates that the minimum password length is eight characters.

**Actual result:** —  
**Status:** Not run

---

## TC-REG-005 — Verify registration is rejected when passwords do not match

**Test type:** Negative

**Preconditions:** Registration page is open; user is logged out. Username and email are not registered.

**Test data:** Username `testUser`; email `testEmail8287@example.com`; password `testPass910`; confirmation `testPass911`. Use a fresh unique username/email or reset test data between cases.

### Steps

1. Enter the specified username.
2. Enter the specified email.
3. Enter the specified password.
4. Enter the specified confirmation password.
5. Click Register.

### Expected result

- Registration does not complete; user remains on the registration page.
- A validation message indicates that the passwords do not match.

**Actual result:** —  
**Status:** Not run

---

## TC-REG-006 — Verify registration accepts an eight-character password

**Test type:** Positive / Boundary

**Preconditions:** Registration page is open; user is logged out. Username and email are not registered.

**Test data:** Username `testUser`; email `testEmail8287@example.com`; password `testPass`; confirmation `testPass`. Use a fresh unique username/email or reset test data between cases.

### Steps

1. Enter the specified username.
2. Enter the specified email.
3. Enter the specified password.
4. Enter the specified confirmation password.
5. Click Register.

### Expected result

- Registration succeeds and a new account is created.
- User is redirected to the confirmation, login or account page specified by the application.

**Actual result:** —  
**Status:** Not run

---

## TC-REG-007 — Verify registration accepts a nine-character password

**Test type:** Positive / Boundary

**Preconditions:** Registration page is open; user is logged out. Username and email are not registered.

**Test data:** Username `testUser`; email `testEmail8287@example.com`; password `testPass1`; confirmation `testPass1`. Use a fresh unique username/email or reset test data between cases.

### Steps

1. Enter the specified username.
2. Enter the specified email.
3. Enter the specified password.
4. Enter the specified confirmation password.
5. Click Register.

### Expected result

- Registration succeeds and a new account is created.
- User is redirected to the confirmation, login or account page specified by the application.

**Actual result:** —  
**Status:** Not run
