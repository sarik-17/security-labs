# Writeup: SQL injection vulnerability allowing login bypass

**Platform:** PortSwigger Web Security Academy
**Difficulty:** Apprentice
**Topic:** SQL injection

## Goal
Log in as the `administrator` user without knowing the password.

## What I did
1. Opened the lab and went to the login page (My account).
2. Before the attack, a wrong username or password gave an "Invalid username or password" error.

   <img width="1920" height="1080" alt="Screenshot 2026-12-23 213029" src="https://github.com/user-attachments/assets/937f9092-347b-4beb-a7c3-1090a404bc07" />


3. Entered this in the login form:
   - **Username:** `administrator'--`
   - **Password:** anything (for example `test`)
4. After the attack, I was logged in as administrator and the lab was marked solved.

   <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ac919558-91f7-4b10-9dc0-9674256dd5c8" />


## Why it worked
- **Original query:** `SELECT * FROM users WHERE username = 'administrator' AND password = 'test'`
- **Query after my input:** `SELECT * FROM users WHERE username = 'administrator'--' AND password = 'test'`
- **Quote:** The `'` closed the username string early.
- **Comment (--):** This turned the password check into a comment, so only the username was checked.
- **Root cause:** The app put my input straight into the SQL query, so the database treated my input as code instead of plain data.

## Fix
- **Parameterized queries:** Send user input separately from the query so it can never change the query's logic.
- **Least privilege:** Limit what the app's database account can access.

## Takeaway
A SQL comment in the username field can remove the password check from the query.
