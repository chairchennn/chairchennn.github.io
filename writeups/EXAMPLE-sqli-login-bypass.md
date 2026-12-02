<!-- 這是一篇「寫好的範例」，給你看高品質 writeup 長怎樣。你自己的題目照這個架構寫就好。 -->

# SQL Injection — Login Bypass (PortSwigger Lab)

| | |
|---|---|
| **Platform** | PortSwigger Web Security Academy |
| **Difficulty** | Apprentice |
| **Category** | Web — SQL Injection (OWASP A03: Injection) |
| **Date** | 2026-12-18 |
| **Skills** | Burp Suite, SQL injection, authentication |

## Summary
The login form builds a SQL query by concatenating user input directly into the query string. By injecting a comment sequence after a known username, I bypassed password verification and authenticated as the administrator without knowing the password.

## 1. Reconnaissance
The lab presents a standard login page at `/login`. Using Burp Suite, I intercepted the login POST request to see exactly what the form submits:

```
POST /login HTTP/1.1
Host: lab.web-security-academy.net
Content-Type: application/x-www-form-urlencoded

username=wiener&password=test
```

## 2. Enumeration
I tested the `username` field with a single quote (`'`). The server returned a 500 Internal Server Error, which strongly suggests the input is being placed into a SQL query unsanitised — a classic SQL injection signal.

## 3. The Vulnerability — why it exists
- **Type:** SQL Injection (OWASP A03: Injection)
- **Root cause:** The application builds its authentication query by concatenating the username straight into the SQL string, e.g.
  `SELECT * FROM users WHERE username = '<input>' AND password = '<input>'`.
  Because the input is not parameterised, an attacker can change the *structure* of the query, not just its data.

## 4. Exploitation — how to abuse it
I set the username to `administrator'--` and left the password as anything. The `--` starts a SQL comment, so everything after it (the password check) is ignored:

```
username=administrator'--&password=x
```

The resulting query becomes:

```sql
SELECT * FROM users WHERE username = 'administrator'--' AND password = 'x'
```

The password condition is commented out, the query returns the administrator row, and the app logs me in as administrator.

*(Screenshot: logged-in session showing the administrator account — redacted.)*

## 5. Impact
Full authentication bypass. An attacker can log in as any known user, including the administrator, with no valid password — leading to complete account takeover and access to all admin functionality.

## 6. Remediation — how to fix it
- **Use parameterised queries (prepared statements)** so user input can never change the query structure.
- Apply **least privilege** to the database account the app uses.
- Add input validation and generic error messages (don't leak SQL errors to users).

## 7. Lessons learned
A single quote causing a 500 error is often the first and fastest sign of SQL injection. Understanding *why* the query breaks (structure vs data) made the exploit obvious instead of guesswork.

---
> ⚠️ Tested only in PortSwigger's authorised lab environment. No real systems or data involved.
