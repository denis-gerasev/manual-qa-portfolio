**Output:** **5** test cases for a login form.

### Test scenario

is a high level description of **what** to test

### Test case

is a low level description with exact steps of **how** to test

### Preconditions

are the specific conditions or requirements that must be true before executing the first step

### Expected result

predefined and specific description of what should happen

### Actual result

what actually happens when the steps are executed

[https\://practicetestautomation.com/](https://practicetestautomation.com/)

### ID: Login\_001

Title: Verify login with valid credentials

Preconditions:

- User account with valid credentials exists:  
  - Username: `student`  
  - Password: `Password123`  
- User is on login page  
- User is logged out

Steps:

1. Enter username `student` into Username field  
2. Enter password `Password123` into Password field  
3. Click Submit button

Expected result:

- User is redirected to successful login page  
- URL contains `/logged-in-successfully/`  
- Success message is displayed  
- Log out button is visible

Actual result: —

Status: Not run

### ID: Login\_002

Title: Verify login is rejected with incorrect password

Preconditions:

- User account with valid credentials exists:  
  - Username: `student`  
  - Password: `Password123`  
- User is on login page  
- User is logged out

Steps:

1. Enter username `student` into Username field  
2. Enter password `Password124` into Password field  
3. Click Submit button

Expected result:

- Login is not successful  
- User remains on login page  
- Error message `Invalid Username or Password` is displayed

Actual result: —

Status: Not run

### ID: Login\_003

Title: Verify login is rejected with empty Username and Password fields

Preconditions:

- User is on login page  
- User is logged out

Steps:

1. Leave Username and Password field empty  
2. Click Submit button

Expected result:

- Login is not successful  
- User remains on login page  
- Validation message is displayed

Actual result: —

Status: Not run

### ID: Login\_004

Title: Verify login is rejected with incorrect username

Preconditions:

- Known valid credentials are available:  
  - Username: `student`  
  - Password: `Password123`  
- User is on login page  
- User is logged out

Steps:

1. Enter username `student1` into Username field  
2. Enter password `Password123` into Password field  
3. Click Submit button

Expected result:

- Login is not successful  
- User remains on login page  
- Error message `Invalid Username or Password` is displayed

Actual result: —

Status: Not run

### ID: Login\_005

Title: Verify user can logout successfully

Preconditions:

- User is on successful login page  
- User is logged in

Steps:

1. Click Log out button

Expected result:

- User is redirected to login page  
- Login page is displayed

Actual result: —

Status: Not run