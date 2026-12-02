# Registration test suite

**Scope:** Hypothetical registration form  
**Execution:** Not run

## Assumed requirements

- Username, email, password and confirmation password are required.
- Username and email must be unique.
- Email must have a valid format.
- Password must contain at least eight characters; confirmation must match.
- Successful registration creates an account and redirects to a confirmation, login or account page.

## Shared preconditions

Registration page is open and user is logged out. Any valid username and email used in a case must not already be registered; reset or vary unique data between cases.

## TC-REG-001 — Verify registration with valid data

**Test type:** Positive

**Test data:** Username "testUser"; email "testEmail8287@example.com"; password "testPass910"; confirmation "testPass910".

**Steps:**

1. Enter the specified username
2. Enter the specified email
3. Enter the specified password
4. Enter the specified confirmation password
5. Click "Register"

**Expected result:**

- Registration succeeds and a new account is created.
- User is redirected to the confirmation, login or account page specified by the application.

## TC-REG-002 — Verify registration is rejected when all mandatory fields are blank

**Test type:** Negative

**Test data:** All fields blank.

**Steps:**

1. Leave all required fields blank
2. Click "Register"

**Expected result:**

- Registration does not complete; user remains on the registration page.
- Validation messages identify the required fields.

## TC-REG-003 — Verify registration is rejected with an invalid email format

**Test type:** Negative

**Test data:** Username "testUser"; email "testEmail8287example.com"; password "testPass910"; confirmation "testPass910".

**Steps:**

1. Enter the specified username
2. Enter the specified email
3. Enter the specified password
4. Enter the specified confirmation password
5. Click "Register"

**Expected result:**

- Registration does not complete; user remains on the registration page.
- A validation message indicates that the email format is invalid.

## TC-REG-004 — Verify registration is rejected with a seven-character password

**Test type:** Negative / Boundary

**Test data:** Username "testUser"; email "testEmail8287@example.com"; password "testPas"; confirmation "testPas".

**Steps:**

1. Enter the specified username
2. Enter the specified email
3. Enter the specified password
4. Enter the specified confirmation password
5. Click "Register"

**Expected result:**

- Registration does not complete; user remains on the registration page.
- A validation message indicates that the minimum password length is eight characters.

## TC-REG-005 — Verify registration is rejected when passwords do not match

**Test type:** Negative

**Test data:** Username "testUser"; email "testEmail8287@example.com"; password "testPass910"; confirmation "testPass911".

**Steps:**

1. Enter the specified username
2. Enter the specified email
3. Enter the specified password
4. Enter the specified confirmation password
5. Click "Register"

**Expected result:**

- Registration does not complete; user remains on the registration page.
- A validation message indicates that the passwords do not match.

## TC-REG-006 — Verify registration accepts an eight-character password

**Test type:** Positive / Boundary

**Test data:** Username "testUser"; email "testEmail8287@example.com"; password "testPass"; confirmation "testPass".

**Steps:**

1. Enter the specified username
2. Enter the specified email
3. Enter the specified password
4. Enter the specified confirmation password
5. Click "Register"

**Expected result:**

- Registration succeeds and a new account is created.
- User is redirected to the confirmation, login or account page specified by the application.

## TC-REG-007 — Verify registration accepts a nine-character password

**Test type:** Positive / Boundary

**Test data:** Username "testUser"; email "testEmail8287@example.com"; password "testPass1"; confirmation "testPass1".

**Steps:**

1. Enter the specified username
2. Enter the specified email
3. Enter the specified password
4. Enter the specified confirmation password
5. Click "Register"

**Expected result:**

- Registration succeeds and a new account is created.
- User is redirected to the confirmation, login or account page specified by the application.
