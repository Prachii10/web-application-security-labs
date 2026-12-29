# Lab 02 - SQL Injection: Login Bypass

## Platform
PortSwigger Web Security Academy

## Difficulty
Apprentice

## Status
Completed

## Vulnerability
SQL Injection (CWE-89)

## Objective
Bypass the application's authentication mechanism
and log in as the administrator.

## Vulnerability Analysis

The application is vulnerable to SQL injection
because user-controlled input is directly
incorporated into the authentication query.

## Original SQL Query

```sql
SELECT * FROM users
WHERE username = 'administrator'
AND password = 'password';
```

## Testing Methodology

1. Opened the vulnerable login page.
2. Identified the username and password fields.
3. Injected SQL syntax into the username field.
4. Bypassed password verification.
5. Successfully logged in as the administrator.

## Payload

```sql
administrator'--
```

## Modified SQL Query

```sql
SELECT * FROM users
WHERE username = 'administrator'--'
AND password = 'password';
```

## Explanation

- The single quote terminates the username string.
- The double hyphen comments out the remaining query.
- The password verification condition is bypassed.
- The application authenticates the administrator
  without validating the correct password.

## Impact

- Authentication bypass
- Unauthorized account access
- Privilege escalation
- Potential exposure of sensitive information

## Remediation

- Use parameterized queries and prepared statements.
- Avoid constructing SQL queries using user input.
- Implement secure authentication mechanisms.
- Apply the principle of least privilege.

## Evidence

![Lab Solved](solved.png)

## Key Learning

Improper handling of user input in authentication
queries can compromise the entire login mechanism.

## Disclaimer

Testing was performed exclusively in an authorized
PortSwigger educational lab environment.
