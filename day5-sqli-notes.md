# Day 5: SQL Injection (Theory)

**Source:** PortSwigger Web Security Academy, SQL injection

## What is SQL injection?
- **SQL injection (SQLi):** The attacker puts SQL code into an input field, and the app runs it as part of its own database query.
- **SQL:** The language used to talk to a database, for example to read, add or change data.
- **Database query:** A request the app sends to the database, like "give me all products in the Gifts category".
- **Root cause:** The app builds the query by gluing user input directly into the query string, so the database can't tell data from code.

## Impact
- **Data theft:** Attackers can read passwords, user details and other private data.
- **Data modification:** They can change or delete records.
- **Auth bypass:** They can log in without knowing the password.
- **Wider attacks:** In some cases they can take over the server or move deeper into the system.

## Retrieving hidden data
- **Idea:** A query like `SELECT * FROM products WHERE category = 'Gifts' AND released = 1` hides unreleased items.
- **Attack:** Inject `'--` to turn the rest of the query into a comment, which removes the `released = 1` filter.
- **Always-true trick:** Adding `OR 1=1` makes the condition true for every row, so everything is returned.

## Subverting application logic
- **Idea:** A login query like `SELECT * FROM users WHERE username = 'x' AND password = 'y'` checks both fields.
- **Attack:** Entering `administrator'--` as the username comments out the password check.
- **Result:** The app logs you in as that user without a password.

## Prevention
- **Parameterized queries (prepared statements):** Input is sent separately from the query, so it can never be treated as SQL code.
- **Input validation:** Allow only expected input, but don't rely on this alone.
- **Least privilege:** Give the app's database account only the access it needs.

## Key takeaway
- **One-line summary:** SQLi happens when user input is treated as part of the SQL query instead of as plain data, and parameterized queries fix it.
- **Still to understand:** How `UNION` attacks pull data from other tables (next topic).
