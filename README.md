# RentEz - Property Rental & Management Platform

<div align="center">
  <h3>🏠 Connecting Property Owners and Tenants Seamlessly</h3>
  <p>A full-stack MERN application for property rental and management</p>
</div>

---

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Running the Application](#-running-the-application)
- [API Documentation](#-api-documentation)

---

## ✨ Features

### For Property Owners
- ✅ Add, edit, and delete property listings
- ✅ Upload multiple property images (Cloudinary integration)
- ✅ Dashboard to view all listed properties
- ✅ Manage rent payment history for tenants
- ✅ Real-time chat with potential tenants

### For Tenants
- ✅ Browse and filter properties by location, price, bedrooms, etc.
- ✅ View property details with interactive maps (Mapbox)
- ✅ Real-time chat with property owners
- ✅ Track rent payment status
- ✅ Receive automated monthly rent reminders via email

### General Features
- ✅ JWT-based authentication
- ✅ Role-based access control (Owner/Tenant)
- ✅ Real-time messaging with Socket.io
- ✅ Responsive design with Tailwind CSS
- ✅ Interactive property location maps

---

## 🛠 Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **JWT** - Authentication
- **Socket.io** - Real-time communication

### Frontend
- **React** - UI library
- **Vite** - Build tool
- **Tailwind CSS** - Styling
- **React Router** - Navigation
- **Axios** - HTTP client
- **Socket.io Client** - Real-time messaging
- **Mapbox GL** - Interactive maps
- **Lucide React** - Icons

---

## 📂 Project Structure

```
RentEz/
├── client/                 # Frontend React application
│   ├── src/
│   │   ├── components/     # Reusable components
│   │   ├── pages/          # Page components
│   │   ├── context/        # Context providers
│   │   ├── hooks/          # Custom hooks
│   │   ├── services/       # API services
│   │   ├── App.jsx         # Main app component
│   │   └── main.jsx        # Entry point
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
├── server/                 # Backend Express application
│   ├── config/             # Configuration files
│   ├── controllers/        # Route controllers
│   ├── models/             # Mongoose models
│   ├── middleware/         # Custom middleware
│   ├── routes/             # API routes
│   ├── utils/              # Utility functions
│   ├── server.js           # Entry point
│   └── package.json
│
├── .gitignore
├── package.json            # Root package.json
└── README.md
```


## 🏃 Running the Application

### Development Mode

#### Option 1: Run both client and server together (Recommended)
```bash
# From the root directory
npm run dev
```

#### Option 2: Run separately
```bash
# Terminal 1 - Start backend server
cd server
npm run dev

# Terminal 2 - Start frontend client
cd client
npm run dev
```

The application will be available at:
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:5000
- **API Health Check**: http://localhost:5000/api/health

### Production Build

```bash
# Build frontend
cd client
npm run build

# Start backend in production mode
cd ../server
npm start
```

---

## 📚 API Documentation

### Authentication Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| POST | `/api/auth/signup` | Register a new user | No |
| POST | `/api/auth/login` | Login user | No |
| GET | `/api/auth/profile` | Get current user profile | Yes |
| PUT | `/api/auth/profile` | Update user profile | Yes |

### Property Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/properties` | Get all properties (with filters) | No |
| GET | `/api/properties/:id` | Get single property | No |
| POST | `/api/properties` | Create new property | Yes (Owner) |
| PUT | `/api/properties/:id` | Update property | Yes (Owner) |
| DELETE | `/api/properties/:id` | Delete property | Yes (Owner) |
| GET | `/api/properties/owner/my-properties` | Get owner's properties | Yes (Owner) |

### Rent Payment Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/rent/tenant` | Get tenant's payments | Yes (Tenant) |
| GET | `/api/rent/owner` | Get owner's payments | Yes (Owner) |
| POST | `/api/rent` | Create rent payment | Yes (Owner) |
| PUT | `/api/rent/:id` | Update payment status | Yes |
| GET | `/api/rent/stats` | Get payment statistics | Yes |

### Chat Endpoints

| Method | Endpoint | Description | Auth Required |
|--------|----------|-------------|---------------|
| GET | `/api/chat/conversations` | Get all conversations | Yes |
| GET | `/api/chat/:userId` | Get messages with user | Yes |
| PUT | `/api/chat/:userId/seen` | Mark messages as seen | Yes |

---

