# OrangeHRM API Testing – Postman

## Project Overview
This project demonstrates manual API testing using Postman on the OrangeHRM demo application, focusing on the Employee Management (PIM) module.

## Tools & Technologies
- Postman
- REST APIs
- JavaScript (Postman Test Scripts)
- JSON
- GitHub

## Test Coverage
The Postman collection includes 8 API requests covering:

1. **List Employees** – Validate successful response, employee data structure, and employee IDs.
2. **Search Employees** – Verify employee search using a partial name.
3. **Employee List Pagination** – Validate pagination limits and check for duplicate employees across pages.
4. **Invalid Pagination Parameters** – Verify error handling for an invalid limit.
5. **Invalid Employee Number** – Verify error handling for an invalid employee ID.
6. **Employee by ID** – Validate retrieving a specific employee.
7. **Missing Authorization** – Verify unauthorized access handling.
8. **Invalid Authorization** – Validate redirect behavior when using an invalid token.

## Validation Techniques
- HTTP status code validation (200, 401, 302, 422)
- JSON response validation
- Data type and array validation
- Search result verification
- Pagination and duplicate detection
- Negative testing
- Authorization testing

## How to Run
1. Import the Postman collection JSON file.
2. Open the OrangeHRM demo application and establish an authenticated session.
3. Configure the `OrangeHRM Demo` environment with a valid `authToken` value.
4. Select the environment in Postman.
5. Run the requests individually or use the Collection Runner.

**Note:** Authentication details are not included in this repository. The shared demo application may change its data or authentication behavior.

## Test Execution
All 8 requests passed during the final Postman Collection Runner execution.

## Application Under Test
https://opensource-demo.orangehrmlive.com/
