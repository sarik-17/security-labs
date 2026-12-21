# Writeup: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

**Platform:** PortSwigger Web Security Academy
**Difficulty:** Apprentice
**Topic:** SQL injection

## Goal
Make the shop show products that are not released yet, which are normally hidden.

## What I did
1. Opened the lab and clicked a product category. The URL had a `category` parameter, e.g. `/filter?category=Gifts`.
2. Before the attack, only released products in that category were shown.

   ![Before injection](screenshots/before.png)

3. Changed the `category` value in the URL to this payload:
