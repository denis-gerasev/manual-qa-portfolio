## Theory

### Positive

Verifies whether system works as intended when user follow's happy path E.g. enter **valid** credentials for login

### Negative

Ensures that system handles errors gracefully with invalid inputs E.g. enter invalid/unexpected credentials for login

### Boundary or Boundary Value Analysis (BVA)

It focuses mainly on the edges of input ranges, typically testing minimum, maximum, and just-outside-range values to identify errors Programmers often write `if (age > 18)` when they meant `if (age >= 18)`. A negative test (Age \= 5\) won't find that bug. Only a **Boundary Test** (Age \= 18\) will

### Edge

Checks the system behavior in extreme or rare situations E.g. brief lost of network connection while processing the payment

### Destructive

While other test cases want system to function correctly, destructive test case intent is to see how system breaks and recovers E.g. script injection, recourse exhaustion, physically unplug battery mid update

## Test cases

**Assumptions:**

- Registration form contains Username, Email, Password, Confirm Password  
- All fields are required  
- Password must contain at least 8 characters  
- Username and Email must be unique  
- Successful registration redirects user to a confirmation, login, or account page

### Title: Verify successful registration with password minimum allowed length (positive boundary)

ID: Registration\_008

Preconditions:

- Username `testUser` is not already registered  
- Email `testEmail8287@example.com` is not already registered  
- User is on register page  
- User is logged out

Steps:

1. Enter `testUser` for Username  
2. Enter `testEmail8287@example.com` for Email  
3. Enter `testPass` for Password  
4. Enter `testPass` for Confirm Password  
5. Click Register button

Expected result:

- Registration is successful  
- New user account is created  
- User is redirected to confirmation or login page

Actual result: —

Status: Not run

### ID: Registration\_009

**Title:** Verify registration fails with password shorter than 8 characters

**Preconditions:**

- Username `testUser` is not already registered  
- Email `testEmail8287@example.com` is not already registered  
- User is on register page  
- User is logged out

**Steps:**

1. Enter `testUser` for Username  
2. Enter `testEmail8287@example.com` for Email  
3. Enter `testPas` for Password  
4. Enter `testPas` for Confirm Password  
5. Click Register button

**Expected result:**

- Registration is not successful  
- User remains on the register page  
- Validation message indicates password must contain at least 8 characters

**Actual result:** —  
**Status:** Not run