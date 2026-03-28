# SQL Filters: Security Investigation Portfolio

## Project Description
In this project, I used SQL queries to investigate potential security issues within an organization. The analysis focused on login activity and employee data to identify suspicious behavior, such as failed login attempts outside business hours, unusual login locations, and employees requiring system updates. By applying SQL filtering techniques, I was able to extract meaningful insights from structured datasets and support security decision-making.

---

## Retrieve After-Hours Failed Login Attempts

SELECT *
FROM log_in_attempts
WHERE login_time > '18:00:00'
AND success = 0;

Explanation:
This query filters login attempts that occurred after 18:00 (after business hours) and where the login was unsuccessful (success = 0). This helps identify potentially suspicious access attempts.

---

## Retrieve Login Attempts on Specific Dates

SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-09'
OR login_date = '2022-05-08';

Explanation:
This query retrieves login activity for a specific incident date and the day before. The OR operator ensures both dates are included in the results.

---

## Retrieve Login Attempts Outside of Mexico

SELECT *
FROM log_in_attempts
WHERE country NOT LIKE 'MEX%';

Explanation:
This query filters out all login attempts originating from Mexico (including variations like "MEX" or "MEXICO"). The NOT LIKE operator excludes matching patterns.

---

## Retrieve Employees in Marketing

SELECT *
FROM employees
WHERE department = 'Marketing'
AND office LIKE 'East%';

Explanation:
This query retrieves employees in the Marketing department located in East building offices. The LIKE operator is used with % to match all East office variations.

---

## Retrieve Employees in Finance or Sales

SELECT *
FROM employees
WHERE department = 'Finance'
OR department = 'Sales';

Explanation:
This query retrieves employees from either the Finance or Sales departments using the OR operator.

---

## Retrieve All Employees Not in IT

SELECT *
FROM employees
WHERE department != 'Information Technology';

Explanation:
This query excludes employees in the IT department using the NOT condition (!=). It returns all other employees who require updates.

---

## Summary

This project demonstrates the use of SQL filtering techniques to analyze organizational data for security purposes. Key concepts applied include filtering by time, date, and text patterns, as well as combining conditions using AND, OR, and NOT. These queries allow for efficient identification of suspicious login activity and targeted system updates, showcasing practical skills in data analysis and cybersecurity.

---

## Key Skills Demonstrated

* SQL filtering using WHERE
* Logical operators: AND, OR, NOT
* Pattern matching with LIKE
* Time and date filtering
* Data-driven security analysis

---

