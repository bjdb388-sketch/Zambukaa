# Aura Barbershop Demo

This is a static frontend that relies on ES modules and external CDNs.
It **must be served over HTTP/HTTPS**; opening `index.html` directly with the
`file://` protocol prevents the scripts from loading and leaves the
preloader active, resulting in a black screen.

## Quick Start

From the project root (`c:\Users\ali el lol\OneDrive\Desktop\زمبوكا`):

```powershell
# Python (built‑in)
python -m http.server 5500
# then open http://localhost:5500 in your browser
```

or use any simple server such as [http-server](https://www.npmjs.com/package/http-server) or the **Live Server** VS Code extension.

## Notes

* A fallback script in `index.html` now hides the preloader and shows an
  alert if the page is loaded via `file:` so you'll at least see the markup
  instead of a black screen.
* Paths containing spaces are URL‑encoded to avoid issues.
* **Admin account** – the demo doesn't create an admin user automatically.
  You can either log in with credentials you set up earlier via the Appwrite
  console or use the new **Register** link on the admin login page
  (`admin-register.html`) to create one. Without an account the login form
  will always fail with an "invalid credentials" error.

