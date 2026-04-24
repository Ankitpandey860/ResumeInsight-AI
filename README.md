# 🚀 AI Resume Analyzer (MERN + Gemini API)

An intelligent Resume Analysis platform built using the MERN stack that evaluates resumes, extracts skills, generates insights, and provides improvement suggestions using AI.

This project helps users understand how well their resume performs and what improvements are needed to increase ATS compatibility and technical alignment with job requirements.

---

# 📌 Features

✅ Resume PDF Upload
✅ AI-powered resume content analysis
✅ Skill extraction from resume
✅ Resume quality insights and suggestions
✅ MongoDB storage for document tracking
✅ Real-time backend processing support
✅ Secure environment variable configuration
✅ Modular MERN architecture

---

# 🧠 Tech Stack

### Frontend

* React (Vite)
* Axios
* CSS / Component-based UI structure

### Backend

* Node.js
* Express.js
* REST API architecture

### Database

* MongoDB Atlas
* Mongoose ODM

### AI Integration

* Google Gemini API

### Additional Tools

* Multer (file upload handling)
* Socket-based processing support
* Background job recovery system

---

# ⚙️ Project Architecture

```
Frontend (React)
        ↓
Express API Routes
        ↓
Controllers
        ↓
AI Processing Layer (Gemini API)
        ↓
MongoDB Storage
        ↓
Response Dashboard UI
```

---

# 📂 Folder Structure

```
AI-Resume-Analyzer
│
├── backend
│   ├── config
│   ├── controllers
│   ├── jobs
│   ├── middleware
│   ├── models
│   ├── routes
│   ├── utils
│   └── server.js
│
├── frontend
│   ├── src
│   ├── components
│   ├── pages
│   └── services
```

---

# 🔐 Environment Variables Setup

Create a `.env` file inside the backend folder:

```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
GEMINI_API_KEY=your_gemini_api_key
```

---

# 🛠 Installation Guide

### Clone repository

```
git clone <your-repo-url>
cd AI-Resume-Analyzer
```

### Install backend dependencies

```
cd backend
npm install
npm run dev
```

### Install frontend dependencies

```
cd ../frontend
npm install
npm run dev
```

Open browser:

```
http://localhost:5173
```

---

# 📊 Use Cases

* Resume strength evaluation
* ATS-style keyword detection
* Skill extraction automation
* Resume improvement recommendations
* Internship/job preparation support

---

# 🔮 Planned Enhancements

⬜ Resume vs Job Description matching score
⬜ Skill-gap learning roadmap generator
⬜ Section-wise resume scoring
⬜ Resume improvement suggestions by category
⬜ User dashboard with history tracking

---

# 👨‍💻 Author

Ankit Pandey
Built as part of a MERN + AI integration learning and portfolio project focused on intelligent document analysis systems.

---

# ⭐ If you found this useful

Consider giving the project a star and sharing feedback!
