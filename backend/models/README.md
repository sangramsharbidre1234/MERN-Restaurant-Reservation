# MERN Stack Restaurant Reservation System

## 1. Project Overview
This is a full-stack Restaurant Reservation System developed using the MERN stack. Users can submit their personal details and reserve a table by selecting a date and time.

## 2. Project Objective
The main objective is to make restaurant table reservations easy and convenient. Users can submit reservation details through a web application, and the backend stores the information in MongoDB.

## 3. Technologies Used

### Frontend
- React.js
- JavaScript
- HTML
- CSS
- Axios
- React Router

### Backend
- Node.js
- Express.js
- REST API

### Database
- MongoDB Atlas
- Mongoose

### Development Tools
- VS Code / Zed
- Postman
- Git and GitHub
- npm

## 4. Project Architecture

The project follows a client-server architecture.

User → React Frontend → Axios API Request → Express Backend → MongoDB Database

## 5. Folder Structure

```text
MERN_STACK_RESTAURANT_RESERVATION/
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── index.html
│
└── PROJECT_EXPLANATION/
    └── README.md
```

*Note: Actual folders may differ depending on the project files.*

## 6. Frontend Working

- React is used to build the user interface.
- Users enter their first name, last name, email, phone number, reservation date and time.
- React useState manages form data.
- Axios sends reservation data to the backend API.
- Toast notifications display success or error messages.

## 7. Backend Working

- Node.js runs the backend server.
- Express.js handles HTTP requests.
- API routes receive reservation requests.
- Controllers process the incoming data.
- Mongoose connects the application to MongoDB.
- Reservation details are saved in the database.

## 8. API Endpoint

**Create Reservation**

Method: POST

Endpoint:
`/api/v1/reservation/send`

Purpose: Receives reservation details from the frontend and stores them in MongoDB.

## 9. Database

MongoDB Atlas is used as the cloud database.

The reservation collection stores:
- First Name
- Last Name
- Email
- Phone Number
- Reservation Date
- Reservation Time

## 10. Reservation Flow

1. User opens the website.
2. User fills out the reservation form.
3. Frontend validates and collects the data.
4. Axios sends a POST request.
5. Backend receives the request.
6. MongoDB stores the reservation.
7. Frontend displays a success message.

## 11. How to Run the Project

### Start Backend
```bash
cd backend
npm install
npm run dev
```

### Start Frontend
Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend URL: `http://localhost:5173`

Backend URL: `http://localhost:4000`

*Make sure your MongoDB connection is configured in the backend environment file.*

## 12. Future Improvements

- User authentication and login.
- Admin dashboard.
- Reservation management.
- Email confirmation.
- Online payment integration.
- Table availability checking.

## 13. My Learning

Through this project, I learned how to connect React with a Node.js and Express backend, create REST APIs, use Axios for API communication, and store reservation data in MongoDB Atlas.