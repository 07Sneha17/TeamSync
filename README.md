# TeamSync – Student Project Team Formation Platform

**Find Teams. Build Ideas. Grow Together.**

TeamSync is a student collaboration platform designed to help college students find and connect with suitable teammates for academic projects, hackathons, and other collaborative activities.

Students can discover potential teammates based on their skills, interests, and project requirements, making team formation easier and more organised.

## Problem Statement

Students often struggle to find the right teammates for college projects. Finding people with suitable technical skills, similar interests, and compatible project goals can be time-consuming.

TeamSync aims to solve this problem by providing a centralized platform for student discovery and team formation.

## Key Features

- **Student Registration & Login:** Create an account and securely log in.
- **Student Profiles:** Maintain personal details and academic information.
- **Skill Showcase:** Add skills to highlight your strengths.
- **Discover Teammates:** Explore potential teammates based on skills and interests.
- **Project Discovery:** Explore projects and their requirements.
- **Connection Requests:** Send and manage teammate requests.
- **Team Formation:** Connect with students and build project teams.
- **Responsive Interface:** Access the platform through a user-friendly interface.

*Note: Some features are planned modules and may still be under development.*

## How TeamSync Works

```text
Student
   ↓
Create Profile
   ↓
Add Skills
   ↓
Find Projects / Teammates
   ↓
Send Request
   ↓
Form Team
```

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas |
| Authentication | JSON Web Token (JWT) |
| Password Security | bcryptjs |
| API Testing | Postman |
| Code Editor | Visual Studio Code |
| Version Control | Git & GitHub |

## Project Structure

```text
TeamSync/
│
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   └── authController.js
│   ├── middleware/
│   │   └── authMiddleware.js
│   ├── models/
│   │   └── User.js
│   ├── routes/
│   │   └── authRoutes.js
│   ├── .env
│   ├── .gitignore
│   ├── package.json
│   └── server.js
│
├── css/
│   └── style.css
│
├── index.html
├── login.html
├── register.html
├── dashboard.html
├── profile.html
├── discover.html
├── projects.html
├── requests.html
├── teams.html
├── messages.html
└── notifications.html
```

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/07Sneha17/TeamSync.git
```

### 2. Open the Project

```bash
cd TeamSync
code .
```

### 3. Install Backend Dependencies

```bash
cd backend
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the `backend` folder:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Replace the placeholder values with your own MongoDB connection string and secret key.

### 5. Start the Backend Server

```bash
npm run dev
```

If the development script is unavailable, use:

```bash
node server.js
```

The backend will run at:

`http://localhost:5000`

### 6. Run the Frontend

Open the project folder in Visual Studio Code and run `index.html` using the **Live Server** extension.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new student |
| POST | `/api/auth/login` | Log in a student |
| GET | `/api/auth/me` | Get the logged-in user's profile |
| PUT | `/api/auth/me` | Update the logged-in user's profile |

Protected endpoints require a valid JWT Bearer token.

## Future Enhancements

- Advanced teammate matching and filtering.
- Project creation and management.
- Real-time messaging.
- Notifications for connection requests.
- Team management dashboard.
- Improved profile customisation.

## Project Team

- **Sneha Singh**
- **Simran Arora**
- **Vidushi Bhatt
