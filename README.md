# 🌱 EcoTrack – Sustainability Tracking Platform

### Infosys Springboard | Batch 7 Project

EcoTrack is a web-based sustainability tracking platform designed to help individuals monitor their carbon footprint, manage environmental goals, and develop eco-friendly habits.

The platform aims to create environmental awareness by allowing users to understand their environmental impact, track their progress, and make more sustainable lifestyle choices.

---

## 🎯 Project Overview

Climate change and environmental pollution are major global challenges. Individual lifestyle choices contribute to environmental impact, but people often lack a simple way to understand and monitor their carbon footprint.

**EcoTrack** aims to address this challenge through a centralized digital platform that supports carbon footprint tracking, sustainability goal management, progress monitoring, and environmental awareness.

## ✨ Key Features

- **User Authentication** – User registration and login.
- **Carbon Footprint Tracking** – Record and monitor carbon emissions.
- **Sustainability Goals** – Create and track personal environmental goals.
- **User Profile Management** – Manage personal account information.
- **Search Functionality** – Search for relevant platform information.
- **Reports and Analytics** – View reports and monitor sustainability progress.
- **Environmental Challenges** – Explore and participate in sustainability challenges.

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js |
| Backend | Node.js |
| Backend Framework | Express.js |
| Database | MongoDB |
| API | REST API |
| Development Tools | VS Code, Git, GitHub |

## 📂 Project Structure

```text
EcoTrack/
│
├── frontend/
│   ├── src/
│   │   └── pages/
│   └── package.json
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

- Node.js and npm
- MongoDB database
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-GITHUB-USERNAME/ecotrack.git
cd ecotrack
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder and configure the required environment variables.

Example configuration:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Add other required email or service credentials if your backend configuration needs them.

Start the backend:

```bash
npm run dev
```

Backend URL:

```text
http://localhost:5000
```

### 3. Frontend Setup

Open a new terminal:

```bash
cd frontend
npm install
```

Create a `.env` file inside the frontend folder:

```env
VITE_API_URL=http://localhost:5000/api
```

Start the frontend:

```bash
npm run dev
```

Open the local URL displayed in your terminal.

## 🔐 Environment Variables

Keep all credentials, API keys, database connection strings, and passwords inside local environment files.

**Never upload `.env` files or private credentials to GitHub.**

## 🌍 Project Objectives

- Encourage awareness of individual carbon footprints.
- Support environmentally responsible lifestyle choices.
- Help users set and achieve sustainability goals.
- Make sustainability progress easier to monitor.
- Promote environmental responsibility through digital technology.

## 🎓 Academic Project Information

| Detail | Information |
|---|---|
| Project Name | EcoTrack |
| Program | Infosys Springboard |
| Batch | Batch 7 |
| Project Domain | Sustainability and Environmental Technology |
| Project Type | Web Application |

## 👩‍💻 Developer

**Varsha S**  
Information Technology  
Easwari Engineering College

## 🚀 Future Enhancements

- Advanced sustainability analytics and visualizations.
- Enhanced environmental recommendations.
- Additional sustainability challenges.
- Improved reporting and progress tracking.
- Administrative dashboard for platform management.

## 📌 Project Status

Developed as part of the Infosys Springboard Batch 7 project.

---

**Building a sustainable future, one step at a time. 🌱**
