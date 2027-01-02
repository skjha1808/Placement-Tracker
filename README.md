
# Placement Tracker

An AI-powered campus placement management platform built using the MERN stack. It provides a centralized system for students and administrators to manage placement opportunities, track applications, evaluate eligibility, and analyze resumes using AI.

<p align="center">
  <a href="https://placement-tracker-skjha-dev.vercel.app/"><strong>Live Demo</strong></a>
  &nbsp; | &nbsp;
  <a href="https://shubham-portfolio-skjha-dev.vercel.app/"><strong>My Portfolio</strong></a>
</p>

---

## Application Preview

A look at the platform's authentication interface and role-based dashboards.

### 1. User Authentication

Secure authentication interface for students and administrators.

![User Authentication](docs/screenshots/authentication.png)

### 2. Student Dashboard

Provides students with an overview of placement activities and access to applications, resume analysis, profile management, and other features.

![Student Dashboard](docs/screenshots/student-dashboard.png)

### 3. Admin Dashboard

Enables administrators to monitor placement activities and manage students, companies, applications, and platform operations.

![Admin Dashboard](docs/screenshots/admin-dashboard.png)

---

## Key Features

### Authentication and Authorization
- Student and administrator authentication.
- Secure password hashing using bcrypt.
- JWT-based authentication.
- Role-based access control.
- Protected routes and API endpoints.

### Student Management
- Student profile and academic information management.
- CGPA, branch, skills, and resume details.
- Student verification.
- Personalized student dashboard.

### Company Management
- Create, view, update, and delete company records.
- Manage job roles, packages, locations, and job types.
- Configure eligible branches and minimum CGPA criteria.
- Manage application deadlines and company status.

### Application Tracking
- Track applications through different placement stages.
- Maintain application notes and relevant dates.
- Prevent duplicate applications.
- Allow administrators to manage student applications.

**Application Statuses:**
- Applied
- OA Cleared
- Interview
- Selected
- Rejected

Interview stages, such as Technical and HR, are managed separately from application statuses.

### Eligibility Management
- Check student eligibility for placement opportunities.
- Evaluate CGPA and branch requirements.
- Consider student verification status.
- Validate application deadlines and company status.
- Check existing applications.

### Dashboard and Analytics
- View placement-related statistics.
- Monitor student, company, and application data.
- Analyze application status distribution.
- View branch-wise application information.
- Track recent placement activities.

### Notification Management
- View notifications.
- Mark individual notifications as read.
- Mark all notifications as read.
- Delete notifications.

### AI-Powered Resume Analyzer
- Analyze PDF resumes using Google Gemini.
- Generate an overall resume score.
- Evaluate resume strengths and weaknesses.
- Identify missing skills.
- Provide ATS-related feedback.
- Evaluate suitability for a target role.
- Generate improvement suggestions and next steps.

**Resume Upload:** PDF files only, with a maximum file size of 5 MB for resume analysis.

---

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React, JavaScript, HTML, CSS |
| Build Tool | Vite |
| Routing | React Router |
| HTTP Client | Axios |
| Data Visualization | Recharts |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcrypt |
| AI Integration | Google Gemini API, @google/genai |
| Resume Processing | Multer, pdf-parse |
| Development Tools | Git, npm |

---

## Application Architecture

The application follows a client-server architecture.

```text
Student / Admin
      |
      v
React Frontend
      |
      v
Axios HTTP Client
      |
      v
Express REST APIs
      |
      v
Node.js Backend
      |
      +------------------+
      |                  |
      v                  v
MongoDB             Google Gemini
(Mongoose)          (AI Resume Analysis)
      |
      v
Application Data
```

---

## Project Structure

```text
Placement-Tracker/
│
├── client/
│   ├── public/
│   │   ├── favicon.svg
│   │   └── icons.svg
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── constants/
│   │   ├── layouts/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── styles/
│   │   └── utils/
│   └── package.json
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── prompts/
│   ├── routes/
│   ├── scripts/
│   ├── seed/
│   ├── services/
│   ├── utils/
│   ├── server.js
│   └── package.json
│
├── docs/
│   └── screenshots/
│       ├── authentication.png
│       ├── student-dashboard.png
│       ├── admin-dashboard.png
│       ├── student-home.png
│       └── resume-upload.png
│
├── .gitignore
└── README.md
```

---

## API Modules

The backend provides REST API modules for the following functionalities:

| Module | Responsibility |
|---|---|
| Authentication | Registration, login, and authentication |
| Students | Student profiles and management |
| Companies | Company and placement opportunity management |
| Applications | Student application tracking |
| Eligibility | Placement eligibility checks |
| Dashboard | Placement statistics and analytics |
| Notifications | Notification management |
| AI | AI-powered resume analysis |

---

## Getting Started

Follow these steps to run the project locally.

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MongoDB database
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/skjha1808/Placement-Tracker.git
cd Placement-Tracker
```

### 2. Backend Setup

Navigate to the server directory:

```bash
cd server
npm install
```

Create a `.env` file inside the `server` directory:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
```

Start the backend development server:

```bash
npm run dev
```

### 3. Frontend Setup

Open a new terminal from the project root and navigate to the client directory:

```bash
cd client
npm install
```

Create a `.env` file inside the `client` directory:

```env
VITE_API_URL=http://localhost:5000/api
```

Start the frontend development server:

```bash
npm run dev
```

The frontend will be available at the local URL provided by Vite.

**Note:** Make sure the backend server is running and the frontend API URL matches the backend's configured address and port.

---

## Security

The application implements several security-related mechanisms:

- Password hashing using bcrypt.
- JWT-based authentication.
- Role-based authorization.
- Protected API routes.
- Environment variables for sensitive configuration.
- PDF file type validation and upload size restrictions for resume analysis.

**Important:** Never commit `.env` files, API keys, database credentials, or other sensitive information to the repository.

---

## Future Enhancements

- Email notifications for important placement updates.
- AI-powered company and job recommendations.
- Resume-to-job description matching.
- Advanced placement analytics and reports.
- Interview preparation resources.

---

## Author

**Shubham Kumar**

B.Tech in Information Technology, JECRC College, Jaipur

- **GitHub:** [skjha1808](https://github.com/skjha1808)
- **LinkedIn:** [Shubham Kumar](https://www.linkedin.com/in/skjha1808/)

---

If you find this project useful, consider giving the repository a star!
