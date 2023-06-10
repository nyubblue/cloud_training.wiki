1. Build front-end and back-end using circleci (docker..., commands)
2. Test front-end and back-end using circleci (docker..., commands)
3. Analyze phase: It would be not be ideal if a package with a known vulnerability left a security hole in our application, giving hackers access to that information! That’s why we should include a job that checks for known vulnerabilities every time we check in new code.
Ex: 

`cd frontend`

`npm install`

`## npm install oauth-sign@^0.9.0`

`npm audit --audit-level=critical`


