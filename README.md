# Inventory Frontend

React frontend for the [Inventory API](https://github.com/m-devpath/Inventory-API).
Log in, then manage your own categories and products.

- **Live app:** https://inventory-frontend-2a5v.onrender.com
- **API:** https://inventory-api-d1q7.onrender.com

> Hosted on free tiers. The backend sleeps when idle, so the first request
> can take about a minute.

## Features

- Register, login, and logout
- Protected routes: logged-out visitors are redirected to the login page
- Automatic logout and redirect when the token is invalid or expired
- Create, edit, and delete categories
- Create, edit, and delete products
- Server error messages shown to the user
- One shared `apiRequest` function that handles the base URL, JSON headers,
  and the auth token

## Tech stack

React, Vite, React Router, plain CSS.
Hosted on Render as a static site.

## Pages

| Route | Description |
|---|---|
| /login | Log in |
| /register | Create an account |
| /dashboard | Categories (protected) |
| /products | Products (protected) |

## Getting started

The backend must be running first (see the API repo).

1. Clone the repo
   ```
   git clone https://github.com/m-devpath/Inventory-Frontend
   cd Inventory-Frontend
   ```
2. Install dependencies
   ```
   npm install
   ```
3. Copy `.env.example` to `.env`
   ```
   VITE_API_URL=http://localhost:5500/api
   ```
4. Start the dev server
   ```
   npm run dev
   ```
   The app runs at `http://localhost:5173`.

## Project structure

```
src/
  api/          shared apiRequest function
  components/   ProtectedRoute
  pages/        Login, Register, Dashboard, Products
  App.jsx       routes only
```

## Deployment notes

- Build command: `npm install && npm run build`, publish directory: `dist`
- Set `VITE_API_URL` before building. Vite bakes it into the files at build
  time.
- Add a rewrite rule `/*` to `/index.html`, or refreshing a page like
  `/dashboard` returns a 404.
- The backend's `FRONTEND_URL` must match this site's address exactly, with
  no trailing slash.

## Known limitations

- The token is stored in `localStorage`, which is simple but readable by any
  script on the page
- The product form can't assign a category yet
- Basic styling
- No automated tests yet