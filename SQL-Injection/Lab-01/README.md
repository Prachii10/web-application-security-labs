# Lab 01 - SQL Injection: Retrieval of Hidden Data

## Platform
PortSwigger Web Security Academy

## Difficulty
Apprentice

## Status
Completed

## Vulnerability
SQL Injection (CWE-89)

## Objective
Retrieve hidden and unreleased products by exploiting
a vulnerable product category filter.

## Original SQL Query

```sql
SELECT * FROM products
WHERE category = 'Gifts' AND released = 1;
```

## Testing Methodology

1. Opened the vulnerable shopping application.
2. Selected the Gifts product category.
3. Identified the category parameter in the URL.
4. Modified the parameter using a SQL injection payload.
5. Successfully retrieved hidden products.

## Payload

```sql
' OR 1=1--
```

## Modified SQL Query

```sql
SELECT * FROM products
WHERE category = '' OR 1=1--' AND released = 1;
```

## Explanation

- The single quote terminates the original SQL string.
- OR 1=1 creates an always-true condition.
- The double hyphen comments out the remaining query.
- The released-product restriction is bypassed.

## Impact

Unauthorized disclosure of hidden application data.

## Remediation

- Use parameterized queries and prepared statements.
- Avoid concatenating user input into SQL queries.
- Implement appropriate database access controls.

## Evidence

![Lab Solved](solved.png)

## Key Learning

User-controlled input must not be directly incorporated
into database queries.

## Tools Used

- Web browser
- PortSwigger Web Security Academy
wq

