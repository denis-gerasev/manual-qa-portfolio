**Assumptions:**

- Registration form contains Username, Email, Password, Confirm Password  
- All fields are required  
- Password must contain at least 8 characters  
- Username and Email must be unique  
- Successful registration redirects user to a confirmation, login, or account page

### ID: Registration\_001

Title: Verify registration with valid data

Preconditions:

- User is on register page  
- User is logged out  
- Username `testUser` is not already registred  
- Email `testuser8287@example.com` is not already registered

Steps:

1. Enter `testUser` for Username  
2. Enter `testEmail8287@example.com` for Email  
3. Enter `testPass910` for Password  
4. Enter `testPass910` for Confirm Password  
5. Click Register button

Expected result:

- Registration is successful  
- New user account is created  
- User is redirected to confirmation or login page

Actual result: —

Status: Not run

### ID: Registration\_002

Title: Verify registration fails when all mandatory fields are left blank

Preconditions:

- User is on register page  
- User is logged out

Steps:

1. Leave all required fields blank  
2. Click Register button

Expected result:

- User remains on register page  
- Appropriate validation messages are displayed for required fields  
- Registration is not completed

Actual result: —

Status: Not run

### ID: Registration\_003

Title: Verify registration fails with invalid email format

Preconditions:

- User is on register page  
- User is logged out

Steps:

1. Enter `testUser` for Username  
2. Enter `testEmail8287example.com` for Email  
3. Enter `testPass910` for Password  
4. Enter `testPass910` for Confirm Password  
5. Click Register button

Expected result:

- User remains on register page  
- Validation message indicates invalid email format  
- Registration is not completed

Actual result: —

Status: Not run

### ID: Registration\_004

Title: Verify registration fails with too short password

Preconditions:

- User is on register page  
- User is logged out

Steps:

1. Enter `testUser` for Username  
2. Enter `testEmail8287@example.com` for Email  
3. Enter `testPas` for Password  
4. Enter `testPas` for Confirm Password  
5. Click Register button

Expected result:

- User remains on register page  
- Validation message indicates password must contain at least 8 characters  
- Registration is not completed

Actual result: —

Status: Not run

### ID: Registration\_005

Title: Verify registration fails with non-matching password and confirm password

Preconditions:

- User is on register page  
- User is logged out

Steps:

1. Enter `testUser` for Username  
2. Enter `testEmail8287@example.com` for Email  
3. Enter `testPass910` for Password  
4. Enter `testPass911` for Confirm Password  
5. Click Register button

Expected result:

- User remains on register page  
- Validation message indicates indicates Password and Confirm Password do not match  
- Registration is not completed

Actual result: —

Status: Not run