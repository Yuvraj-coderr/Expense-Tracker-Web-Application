# Expense Tracker

A full-stack web application for tracking and analyzing personal expenses. Built with React, Node.js/Express, MongoDB, and Tailwind CSS.

## Features

✅ **User Authentication** - Register and login with email/password
✅ **Dashboard** - Visual analytics with pie charts and bar graphs
✅ **Expense Management** - Add, edit, delete expenses with categories
✅ **Budget Tracking** - Set monthly budget and track spending
✅ **Filtering** - Filter expenses by date range, category, and amount
✅ **Analytics** - View spending by category and daily trends
✅ **Responsive Design** - Works on desktop and mobile devices

---

## Tech Stack

**Frontend:**
- React 18
- React Router v6
- Axios (HTTP client)
- Recharts (data visualization)
- Tailwind CSS (styling)
- Vite (build tool)

**Backend:**
- Node.js
- Express.js
- MongoDB
- Mongoose ODM
- JWT Authentication
- Bcrypt (password hashing)

---

## Prerequisites

Before running the application, ensure you have:

- **Node.js** (v16 or higher)
- **npm** (comes with Node.js)
- **MongoDB** (running locally OR MongoDB Atlas cloud account)

### MongoDB Setup

**Option 1: Local MongoDB**
1. Download from: https://www.mongodb.com/try/download/community
2. Install and start the MongoDB service:
   - Windows: `mongod` (Command Prompt or PowerShell)
   - Or use Windows Services → MongoDB Server

**Option 2: MongoDB Atlas (Cloud)**
1. Create free account at: https://www.mongodb.com/cloud/atlas
2. Create a cluster and get connection string
3. Add the connection string to `server/.env` (see Configuration section)

---

## Quick Start (Development Mode)

### 1. Install Dependencies

Navigate to the project root and run:

```bash
npm run install-all
```

This installs packages for both server and client.

### 2. Configure Environment Variables

#### Server Configuration (`server/.env`)

```
MONGO_URI=mongodb://localhost:27017/expense_tracker
PORT=5000
JWT_SECRET=expense_tracker_jwt_secret_key_123456
```

The `.env` file already has these set. Modify if needed!

#### Client Configuration (`client/.env`)

```
VITE_API_URL=http://localhost:5000/api
```

The `.env` file is already configured. Modify only if you change the server port.

### 3. Start the Application

From the project root:

```bash
npm run dev
```

This starts:
- **Backend** on http://localhost:5000
- **Frontend** on http://localhost:3000

You'll see output like:
```
🚀 Expense Tracker Server running on http://localhost:5000
VITE ready in ... ms (port 3000)
```

### 4. Open in Browser

Go to: **http://localhost:3000**

---

## Using the Application

### Registration & Login

1. Click "Register" on the landing page
2. Enter: Name, Email, Password
3. **You'll automatically be redirected to the Dashboard after registration!**
4. Or use "Login" with your registered credentials

### Dashboard

- View total expenses for the current month
- See spending breakdown by category (pie chart)
- View daily spending trends (bar chart)
- Set or edit your monthly budget
- See remaining budget

### Expenses Page

- **Add Expense**: Click "Add Expense" button
- **Filter**: By date range, category, and amount range
- **Edit**: Click the edit icon on any expense
- **Delete**: Click the delete icon (with confirmation)

### Profile Page

- View your account information
- Update your monthly budget

### Navbar

- Navigation links (visible when logged in)
- Logout button to sign out

---

## Running on Same Server (Production Mode)

To deploy with both frontend and backend on one server:

### 1. Build the Frontend

```bash
cd client
npm run build
```

Builds React and outputs static files to `server/public/`

### 2. Start the Backend

```bash
cd server
npm install
npm start
```

Navigate to `http://localhost:5000` (or your configured PORT)
- The Express server serves both the API (`/api/*`) and frontend static files

---

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `PUT /api/auth/update-budget` - Update monthly budget (protected)

### Expenses
- `GET /api/expenses` - Get user's expenses (protected, supports filtering)
- `POST /api/expenses` - Create new expense (protected)
- `PUT /api/expenses/:id` - Update expense (protected)
- `DELETE /api/expenses/:id` - Delete expense (protected)

### Analytics
- `GET /api/expenses/summary` - Get monthly summary and charts data (protected)

---

## Troubleshooting

### MongoDB Connection Error
```
❌ MongoDB Connection Error: connect ECONNREFUSED
```
**Solution:**
- Ensure MongoDB is running (`mongod` command)
- Check `MONGO_URI` in `server/.env` is correct
- Verify MongoDB service is started (Windows Services)

### Port Already in Use
```
Error: listen EADDRINUSE :::5000
```
**Solution:**
- Change `PORT` in `server/.env` (e.g., 5001)
- Update `VITE_API_URL` in `client/.env` (e.g., http://localhost:5001/api)

### Module Not Found Errors
```
Error: Cannot find module 'express'
```
**Solution:**
```bash
npm run install-all
```

### Blank Dashboard or No Data
**Solution:**
- Ensure you're logged in (check browser console for auth errors)
- Verify `JWT_SECRET` is set in `server/.env`
- Check that MongoDB contains your user data

### "Cannot GET /api/..." Errors
**Solution:**
- Verify backend is running on the correct port
- Check `VITE_API_URL` in client `.env` matches backend URL
- Restart the development server

---

## Project Structure

```
expense-tracker/
├── client/                    # React Frontend
│   ├── src/
│   │   ├── components/       # Navbar, ProtectedRoute
│   │   ├── context/          # AuthContext
│   │   ├── pages/            # Dashboard, Expenses, Profile, Login, Register
│   │   ├── utils/            # API configuration
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── .env                  # Environment variables
│   └── vite.config.js
│
├── server/                    # Node.js Backend
│   ├── config/               # Database connection
│   ├── controllers/          # Business logic
│   ├── middleware/           # Authentication middleware
│   ├── models/               # Mongoose schemas
│   ├── routes/               # API endpoints
│   ├── .env                  # Environment variables
│   ├── app.js                # Express app setup
│   └── server.js             # Server entry point
│
├── SETUP.txt                 # Quick setup guide
└── README.md                 # This file
```

---

## Development Tips

### Running Only Frontend
```bash
cd client
npm run dev
```

### Running Only Backend
```bash
cd server
npm run dev
```

### Building for Production
```bash
# Build frontend
cd client
npm run build

# Start backend in production
cd server
npm start
```

### Debugging API Calls
1. Open browser DevTools (F12)
2. Go to Network tab
3. Check request/response for API calls
4. Common issues: Wrong URL, missing token, CORS errors

---

## Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| White screen after login | Not redirected to dashboard | Check browser console for errors, verify API is running |
| "Invalid token" errors | JWT_SECRET not set or changed | Ensure JWT_SECRET in server/.env matches when generating tokens |
| 404 on API endpoints | API URL wrong in client | Update VITE_API_URL in client/.env |
| "Email already exists" | User registration failed | Use different email or check MongoDB for duplicates |
| Charts not showing | No expense data | Add some expenses first on Expenses page |

---

## Future Enhancements

- [ ] Export expenses to CSV/PDF
- [ ] Monthly expense reports
- [ ] Recurring expense templates
- [ ] Multi-currency support
- [ ] Email notifications for budget alerts
- [ ] Dark mode theme
- [ ] Mobile app version

---

## License

ISC

---

## Questions or Issues?

Check:
1. `SETUP.txt` - Quick start guide
2. `Troubleshooting` section above
3. Browser console for error messages
4. Backend logs in terminal for API errors
- The SPA will automatically route to the correct pages and make API calls.

---

## Running Frontend & Backend Separately (Development Mode)

If you prefer to run them independently during development:

### Backend

```bash
cd expense-tracker/server
cp .env.example .env
npm install
npm run dev     # launches on port 5000
```

### Frontend (new terminal)

```bash
cd expense-tracker/client
npm install
# Create .env with (optional):
# VITE_API_URL=http://localhost:5000/api
npm run dev     # launches on port 3000
```

Navigate to `http://localhost:3000` in your browser.

---

## Database

The application uses MongoDB via Mongoose. Two collections:

- `users` (name, email, password hash, monthlyBudget, createdAt)
- `expenses` (userId reference, amount, category, description, date, createdAt)

Ensure the `MONGO_URI` in `.env` points to your MongoDB instance.

---

## Features

1. **Authentication** – User registration, login, JWT tokens
2. **Expense Management** – Add, edit, delete expenses
3. **Filtering** – By date, category, amount
4. **Dashboard** – Charts (pie & bar), total spent, remaining budget
5. **Budget Management** – Set and track monthly budget
6. **Categories** – Food, Travel, Rent, Shopping, Utilities, Other

---

## Environment Variables

Create a `.env` file in the `server` folder:

```
PORT=5000
MONGO_URI=mongodb://localhost:27017/expense_tracker
JWT_SECRET=your_jwt_secret_here
```

---

## Notes

- JWT tokens are stored in `localStorage` by the client.
- Protected routes require a valid token.
- CORS is enabled for development (can be restricted in production).

Enjoy! 🎉
