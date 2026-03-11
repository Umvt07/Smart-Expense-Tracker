# ExpenseTracker

A simple full-stack expense tracking application built with a Node.js/Express backend and a React/Vite frontend. It allows users to sign up, log in, and manage incomes and expenses through a dashboard.

## Project Structure

```
backend/
  controllers/          # Express route handlers
  models/               # Mongoose models (or data structures)
  utils/                # Utility functions (e.g. date filtering)
  testingDATA/          # Sample data for testing

frontend/
  public/               # Static assets
  src/                  # React source code
    components/         # UI components
    pages/              # Page-level components (Dashboard, Expense, Income, Profile)
    assets/             # Colors and dummy data/styles
    App.jsx             # Root component
    index.css           # Global styles
  package.json          # Frontend dependencies and scripts
  vite.config.js?       # Vite configuration (if present)
  README.md             # React/Vite boilerplate information
```

## Technologies Used

- **Backend:** Node.js, Express
- **Frontend:** React, Vite
- **Styling:** CSS modules / plain CSS (check individual components)
- **Linting:** ESLint (frontend)

> ⚠️ Note: The backend does not currently show package configuration in repository; ensure `npm init` and dependencies are set up.

## Getting Started

### Prerequisites

- Node.js (version 14+)
- npm or yarn

### Backend Setup

1. Navigate to the backend folder:
   ```bash
   cd backend
   ```
2. Install dependencies (add `express`, `cors`, `mongoose` or relevant libs):
   ```bash
   npm install
   ```
3. Start the server:
   ```bash
   npm start
   ```
   or if you have `nodemon`:
   ```bash
   npx nodemon index.js
   ```
4. The backend listens on `http://localhost:5000` (or the port configured in the code).

### Frontend Setup

1. Navigate to the frontend folder:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
4. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Usage

- **Sign Up / Login:** Users can create an account or log in using the forms provided.
- **Dashboard:** View a summary of expenses, incomes, and overall balance.
- **Add Transactions:** Use the "Add" form to create new income or expense entries.
- **Filter by Date:** The backend includes a `dateFilter` utility to restrict results by a date range.

## Testing

The `backend/testingDATA` directory contains sample data for manual testing. There is no automated test suite included; consider adding Jest/Mocha or similar.

## Contributing

Feel free to submit pull requests or open issues. Here are a few ideas for improvement:

- Persist data with a database (MongoDB, PostgreSQL, etc.)
- Add authentication with JWT and password hashing
- Improve frontend with form validation and better styling
- Implement automated tests for both backend and frontend

## License

This project is open source and available under the MIT License. Adjust as needed.

---

*Generated for the ExpenseTracker project.*
