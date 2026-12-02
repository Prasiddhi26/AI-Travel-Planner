# AI Travel Planner ✈️

An AI-powered travel planning web application that helps users plan trips and generate personalized travel itineraries with the assistance of Google Gemini AI.

## Overview

AI Travel Planner is a full-stack web application built using the MERN stack. It integrates Google Gemini AI to assist users in generating travel plans based on their requirements.

The application combines a React frontend with a Node.js and Express backend, providing a structured platform for AI-assisted travel planning and user authentication.

## Live Demo

**Live Application:** [Open AI Travel Planner](https://ai-travel-planner-frontend-ay1f.onrender.com/)

Explore the application and experience its AI-assisted travel planning features.

## Key Features

- **AI-Powered Travel Planning:** Uses Google Gemini AI to assist in generating travel plans.
- **Personalized Itineraries:** Helps users create travel plans based on their preferences and requirements.
- **User Authentication:** Uses JWT-based authentication to manage user access.
- **Backend API:** Provides server-side functionality through REST APIs.
- **Database Integration:** Uses MongoDB to manage application data.
- **Responsive User Interface:** Provides an interactive frontend built with React.

## Technology Stack

### Frontend
- React.js
- React Router
- Axios
- JavaScript
- CSS

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JSON Web Token (JWT)
- bcryptjs

### AI Integration
- Google Gemini API
- Google GenAI SDK

## System Architecture

The application follows a client-server architecture.

1. **Frontend:** The React application collects user input and displays the generated travel information.
2. **Backend:** Node.js and Express handle API requests and application logic.
3. **AI Integration:** Google Gemini AI is used to assist with travel plan generation.
4. **Database:** MongoDB stores application data.
5. **Authentication:** JWT is used for user authentication.

## Project Structure

```text
AI-Travel-Planner/
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── README.md
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── utils/
│   ├── package.json
│   └── server.js
│
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Prasiddhi26/AI-Travel-Planner.git
cd AI-Travel-Planner
```

### 2. Set Up the Backend

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder and configure the required environment variables.

Example:

```env
PORT=8000
NODE_ENV=development
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
```

Use the exact variable names expected by your backend code.

Start the backend:

```bash
npm run dev
```

### 3. Set Up the Frontend

Open a new terminal:

```bash
cd frontend
npm install
npm start
```

The React application will start on the local development server.

## Learning Outcomes

Through this project, I gained practical experience in:

- Developing a full-stack web application using the MERN stack.
- Integrating Google Gemini AI into an application.
- Connecting frontend components with backend REST APIs.
- Implementing JWT-based user authentication.
- Working with MongoDB for data storage.
- Organizing application logic using controllers, routes, models, and middleware.

## Future Improvements

- Add more advanced travel customization options.
- Improve itinerary generation and recommendations.
- Enhance the user interface and overall user experience.
- Add additional travel-related features.

## Author

**Prasiddhi Shetty**
