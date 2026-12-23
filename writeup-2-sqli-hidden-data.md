# Writeup: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

**Platform:** PortSwigger Web Security Academy
**Difficulty:** Apprentice
**Topic:** SQL injection

## Goal
Make the shop show products that are not released yet, which are normally hidden.

## What I did
1. Opened the lab and clicked a product category. The URL had a `category` parameter, e.g. `/filter?category=Gifts`.
2. Before the attack, only released products in that category were shown.

   <img width="1920" height="1080" alt="Screenshot 2026-12-23 212407" src="https://github.com/user-attachments/assets/e950d847-8daa-4f9f-81ab-6584c231476f" />



3. Changed the `category` value in the URL to this payload: `/filter?category=Gifts'+OR+1=1--`
4. After the attack, the page showed all products, including the unreleased ones, and the lab was marked solved.

   <img width="1920" height="1080" alt="Screenshot 2026-12-23 212522" src="https://github.com/user-attachments/assets/14a6f4b5-4c9a-4254-b61a-ce386cf36610" />


## Why it worked
- **Original query:** `SELECT * FROM products WHERE category = 'Gifts' AND released = 1`
- **Query after my input:** `SELECT * FROM products WHERE category = 'Gifts' OR 1=1--' AND released = 1`
- **Quote:** The `'` closed the category string early.
- **OR 1=1:** This is always true, so every row matches.
- **Comment (--):** This turned the rest of the query, including `released = 1`, into a comment so it was ignored.
- **Root cause:** The app put my input straight into the SQL query, so the database treated my input as code instead of plain data.

## Fix
- **Parameterized queries:** Send user input separately from the query so it can never change the query's logic.
- **Least privilege:** Limit what the app's database account can access.

## Takeaway
A single quote in a URL parameter can change what a query does when input isn't handled safely.
