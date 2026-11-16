# 🔐 React Login Page

A login page built with **React**, **TypeScript**, **Tailwind CSS** and **shadcn/ui**, focusing on the interface and on form validation.

## Features

- Email and password fields with validation (required fields, email format, minimum password length)
- Error and success messages
- Light and dark mode, with the choice saved in the browser (`localStorage`)
- "Sign in with Google" and "Sign in with GitHub" buttons (visual only for now)
- Responsive layout

> There is no backend yet: the login is simulated. To see the success message, use **admin@email.com** / **1234**.

## Technologies

- React 19 + TypeScript
- Vite
- Tailwind CSS 4
- shadcn/ui (Radix UI) and lucide-react icons

## Getting started

```bash
git clone https://github.com/LBMedeiros/React-Login-Page.git
cd React-Login-Page
npm install
npm run dev
```

Then open **http://localhost:5173**.

## What I learned

- React hooks (`useState`, `useEffect`)
- Typing components and events with TypeScript
- Styling with Tailwind utility classes and reusable shadcn/ui components
- Handling user input and validation
- Persisting a preference (dark mode) in `localStorage`

## Future improvements

- Connect to a real authentication API
- Real Google and GitHub sign-in (OAuth)
- Show/hide password and "forgot password" flow
- Accessible labels for the inputs

## Author

Developed by **Lucas Medeiros** · [GitHub](https://github.com/LBMedeiros)
