# Day 6: Cross-Site Scripting (XSS) Theory

**Source:** PortSwigger Web Security Academy, Cross-site scripting

## What is XSS?
- **Cross-site scripting (XSS):** The attacker gets their own JavaScript to run in another user's browser, on a trusted website.
- **How it works:** The site includes untrusted input in its page without handling it safely, so the browser treats that input as code.
- **Same-origin policy:** Browsers stop one site from reading another site's data. XSS bypasses this because the script runs as part of the trusted site.

## Impact
- **Session theft:** The script can steal cookies or session tokens and hijack the account.
- **Acting as the user:** It can perform actions as the victim, like changing settings or sending messages.
- **Fake content:** It can change the page or show fake login forms to steal credentials.

## Reflected XSS
- **Idea:** The payload comes from the current request, like a URL parameter or search box, and is reflected straight back in the response.
- **Not saved:** Nothing is stored on the server. The victim has to be tricked into opening a crafted link.
- **Example:** A search page that prints `You searched for: [input]` without encoding it.

## Stored XSS
- **Idea:** The payload is saved on the server, for example in a comment, profile or review.
- **Runs for everyone:** It fires every time any user loads the page that shows the saved data.
- **Why it's more dangerous:** The victim doesn't need to click a special link, they only need to visit the page.

## DOM-based XSS (just noted for later)
- **Idea:** The vulnerability is in client-side JavaScript that writes untrusted data into the page, not in the server's response.

## Prevention
- **Output encoding:** Convert special characters like `<` and `>` into safe forms before putting user input into a page, so the browser shows them as text instead of running them.
- **Input validation:** Allow only expected input, but don't rely on this alone.
- **Content Security Policy (CSP):** A browser rule that limits where scripts can come from, as an extra layer of defense.

## SQLi vs XSS
- **Target:** SQLi attacks the database through the backend. XSS attacks other users' browsers through the frontend.
- **Where the code runs:** SQLi runs as SQL on the database server. XSS runs as JavaScript in the victim's browser.
- **Main damage:** SQLi leads to data theft or auth bypass. XSS leads to session theft or acting as the user.
- **Common root cause:** In both, untrusted input is treated as code instead of plain data.
- **Fix:** SQLi is fixed with parameterized queries. XSS is fixed with output encoding.

## Reflected vs Stored (quick comparison)

| | Reflected XSS | Stored XSS |
|---|---|---|
| **Where the payload lives** | In the request (URL or form) | Saved on the server |
| **Who is affected** | Only the person who opens the crafted link | Everyone who views the page |
| **Needs a victim to click a link?** | Yes | No |
| **Typical places** | Search boxes, URL parameters, error messages | Comments, reviews, profiles |

## Basic test payload
- **Simple test:** `<script>alert(1)</script>` shows a pop-up if the input is not encoded.
- **Why alert:** It is a harmless way to prove JavaScript can run on the page. Real attacks would run other code.

## Key takeaway
- **One-line summary:** XSS happens when a site puts user input into a page without encoding it, so the browser runs that input as code.
- **Still to understand:** How DOM-based XSS differs, since it happens in client-side JavaScript instead of the server response.
