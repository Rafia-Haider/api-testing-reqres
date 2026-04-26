# ReqRes API Testing Project

A Postman API testing project testing the ReqRes REST API, covering core HTTP methods with functional and negative test cases.

## Project Overview

| Item | Details |
|---|---|
| API Tested | ReqRes Fake REST API |
| API URL | https://reqres.in |
| Tool Used | Postman |
| Test Types | Functional Testing, Negative Testing |

## Endpoints Tested

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/users?page=2 | Get list of all users |
| GET | /api/users/2 | Get single user by ID |
| GET | /api/users/999 | Get non-existent user (negative test) |
| POST | /api/users | Create a new user |
| PUT | /api/users/2 | Update an existing user |
| DELETE | /api/users/2 | Delete a user |

## Test Cases

| Request | Assertions | Result |
|---|---|---|
| Get All Users | Status 200, data array exists, page is 2 |  Pass |
| Get Single User | Status 200, user ID is 2, has email, first name is Janet |  Pass |
| Get Non-Existent User | Status 404, empty object returned |  Pass |
| Create User | Status 201, name matches, job matches |  Pass |
| Update User | Status 200, name matches, job matches |  Pass |
| Delete User | Status 204, response body is empty |  Pass |

## Files
- `ReqRes API Testing.postman_collection` — Postman collection with all requests and assertions, import into Postman to run

## How to Run
1. Download and install Postman from postman.com
2. Click **Import** in Postman
3. Select the `.postman_collection` file
4. Open the collection and click **Send** on any request to run it
5. Check **Test Results** tab to see pass/fail status

## Tools Used
- Postman: API testing and assertions
- ReqRes: Free fake REST API for testing
