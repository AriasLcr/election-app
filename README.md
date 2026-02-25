[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/aLn8QAa9)

(Reupload since the original repository was private)

### Team Members:
- Gabriel Arias
- Gerrit Wissink
- Kevin Wang
- Jason Wu
- Evan Wologodzew

# Election App

A full-stack web application for managing and conducting elections. Built with a modern tech stack featuring React + Vite for the frontend and a Node.js/Express.js backend API.

## 📖 About

This election application provides a comprehensive platform for creating, managing, and participating in digital elections. The system enables administrators to set up election campaigns, manage candidates, and oversee the voting process, while voters can securely cast their ballots through an intuitive interface.

### Key Features

- **User Authentication & Authorization**: Secure login system with role-based access control
- **Election Management**: Create and configure elections with customizable parameters
- **Candidate Registration**: Add and manage candidate information and profiles
- **Secure Voting**: Ensure one-vote-per-user integrity with secure ballot submission
- **Real-time Results**: View election results and analytics
- **Responsive Design**: Fully responsive interface that works on desktop and mobile devices

### Tech Stack

**Frontend:**
- React - UI component library
- Vite - Fast build tool and dev server
- JavaScript - Primary programming language

**Backend:**
- Node.js & Express RESTful API architecture
- PostgreSQL database for persistent storage

### Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v16 or higher) - [Download here](https://nodejs.org/)
- **npm** or **yarn** - Comes with Node.js
- **Git** - [Download here](https://git-scm.com/)

You can verify your installations by running:
```bash
node --version
npm --version
git --version
```

### Installation

#### 1. Clone the Repository

```bash
git clone https://github.com/AriasLcr/election-app.git
cd election-app
```

#### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Install backend dependencies:

```bash
npm install
# or
yarn install
```

Set up environment variables (create a `.env` file):

```bash
# Example environment variables - adjust based on your backend
PORT=5000
DATABASE_URL=your_database_connection_string
JWT_SECRET=your_secret_key
```

Start the backend server:

```bash
npm start
# or
yarn start
```

The backend should now be running on `http://localhost:5000` (or your configured port).

#### 3. Frontend Setup

Open a new terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install frontend dependencies:

```bash
npm install
# or
yarn install
```

Set up environment variables (create a `.env` file in the frontend directory):

```bash
# Example environment variables
VITE_API_URL=http://localhost:5000/api
```

Start the frontend development server:

```bash
npm run dev
# or
yarn dev
```

The application should now be running on `http://localhost:5173` (Vite's default port).

### 🎯 Usage

1. Open your browser and navigate to `http://localhost:5173`
2. Register a new account or login with existing credentials
3. Explore the features based on your user role:
   - **Admin**: Create elections, add candidates, manage users
   - **Voter**: Browse elections, cast votes, view results

## 📁 Project Structure

```
election-app/
├── backend/           # Backend API server
│   ├── src/          # Source code
│   ├── models/       # Database models
│   ├── routes/       # API routes
│   └── package.json  # Backend dependencies
├── frontend/         # React frontend application
│   ├── src/          # Source code
│   ├── public/       # Static assets
│   └── package.json  # Frontend dependencies
└── README.md         # Project documentation
```

## 🛠️ Development

### Running Tests

```bash
# Frontend tests
cd frontend
npm test

# Backend tests
cd backend
npm test
```

### Building for Production

Frontend:
```bash
cd frontend
npm run build
```

The production-ready files will be in the `frontend/dist` directory.


## 👤 Author

**AriasLcr**
- GitHub: [@AriasLcr](https://github.com/AriasLcr)

## 🙏 Acknowledgments

- Built as part of an academic project for my Database Application Development class
