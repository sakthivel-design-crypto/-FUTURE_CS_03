# API Security Risk Analysis - Future Interns Task 3



## Project Overview



This project presents a read-only API Security Risk Analysis using Postman and the JSONPlaceholder public demo API.



The objective is to inspect API responses, review security-related configurations, document potential risks, classify observations, and recommend security improvements.



## API Tested



- API: JSONPlaceholder

- Endpoint: https://jsonplaceholder.typicode.com/posts/1

- HTTP Method: GET

- Observed Status: 200 OK



## Tools Used



- Postman - API request and response inspection

- JSONPlaceholder - Public demo API

- Windows Notepad - Documentation

- Git and GitHub - Version control and project publication



## Scope of Assessment



- API response inspection

- HTTP security header analysis

- CORS-related header observations

- Authentication configuration review

- Rate-limit header inspection

- Sensitive information review

- Risk classification and recommendations



## Methodology



1. Selected a public demo API.

2. Sent a read-only GET request using Postman.

3. Inspected the JSON response body.

4. Reviewed the HTTP response headers.

5. Checked the authorization configuration.

6. Observed rate-limit-related headers.

7. Reviewed the response for obvious sensitive information.

8. Documented findings and recommendations.



## Key Observations



- The API returned HTTP 200 OK.

- The X-Powered-By header disclosed Express technology.

- CORS-related configuration requires further review.

- The tested endpoint used No Auth, which is expected for this public demo API.

- Rate-limit-related headers were observed, but enforcement was not verified.

- No obvious passwords, API keys, or access tokens were found in the inspected response.



Important: No confirmed security vulnerability was established through the limited read-only testing.



## Project Structure



- 01_API_Documentation - API information

- 02_Postman_Requests - Postman request documentation

- 03_Response_Analysis - API response analysis

- 04_Security_Findings - Security observations

- 05_Risk_Classification - Risk assessment

- 06_Screenshots - Postman evidence

- 07_Final_Report - Final assessment report



## Ethical Statement



Only normal read-only requests were performed against a public demo API. No exploitation, unauthorized access attempts, destructive requests, or denial-of-service testing was conducted.



## Conclusion



This project demonstrates basic API security assessment, HTTP response analysis, security observation documentation, and risk classification using Postman.



## References



- JSONPlaceholder: https://jsonplaceholder.typicode.com/

- Postman: https://www.postman.com/

- Future Interns Task 3: https://futureinterns.com/cyber-security-task-3-2026/


