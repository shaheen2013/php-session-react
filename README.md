# React + PHP Session Auth

A minimal example of cookie-based PHP session login with a separate React frontend, including the CORS settings needed across two ports.

## Tech stack

PHP, React 18 and Vite 5.

## Endpoints

| File | Method | Purpose |
| --- | --- | --- |
| `login.php` | POST | Start a session |
| `protected.php` | GET | Return data to signed-in users only |
| `logout.php` | GET | End the session |

## Getting started

```bash
git clone https://github.com/shaheen2013/php-session-react.git
cd php-session-react
php -S localhost:8000

# in a second terminal
cd frontend
npm install
npm run dev
```

Open http://localhost:5173. The demo login is `user` / `pass`. Responses are printed in the browser console.

## Before using it in a real project

- Check credentials against a database with hashed passwords.
- Regenerate the session ID after login and add CSRF protection.
