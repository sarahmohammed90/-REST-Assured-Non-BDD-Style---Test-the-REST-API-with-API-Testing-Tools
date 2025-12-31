# -REST-Assured-Non-BDD-Style---Test-the-REST-API-with-API-Testing-Tools
 REST Assured Non-BDD Style - Test the REST API with API‑Testing Tools
# E‑Comm API v1 Testing

## Prerequisites
- Postman Desktop App installed
- Node.js installed
- Newman installed globally:
  - `npm i -g newman`

## Setup
1. Import `local.postman_environment.json` into Postman.
2. Import `E-Comm_API_v1_Tests.postman_collection.json`.
3. Update environment variables:
   - **base_url** (e.g., `http://localhost:3000/api/v1`)
   - **user_email**, **user_password**
   - **admin_email**, **admin_password**
4. Ensure your API has at least 5 products for the list assertion, or adjust the test threshold.

## Running tests
- CLI run (generates HTML report):
  ```bash
  newman run E-Comm_API_v1_Tests.postman_collection.json \
    -e local.postman_environment.json \
    --reporters cli,html \
    --reporter-html-export newman-report.html
