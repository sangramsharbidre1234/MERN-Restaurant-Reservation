\# MERN Stack Restaurant Reservation System



\## 1. Project Overview

This is a full-stack Restaurant Reservation System built using the MERN stack. It allows users to book restaurant tables online by submitting their details and preferred reservation date and time.



\## 2. Project Objective

The main objective is to simplify the restaurant table booking process and store reservation details securely in a database.



\## 3. Technologies Used



\*\*Frontend\*\*

\- React.js

\- JavaScript

\- HTML

\- CSS

\- Axios

\- React Router



\*\*Backend\*\*

\- Node.js

\- Express.js

\- REST API



\*\*Database\*\*

\- MongoDB Atlas

\- Mongoose



\*\*Tools\*\*

\- Git and GitHub

\- Postman

\- VS Code / Zed

\- npm



\## 4. Project Architecture



User → React Frontend → Axios → Express Backend → MongoDB Atlas



\## 5. Main Features

\- Restaurant reservation form

\- First name and last name input

\- Email and phone number input

\- Reservation date and time selection

\- Backend API integration

\- MongoDB database storage

\- Success and error notifications



\## 6. Frontend Explanation

React.js is used to create the user interface.



\- useState manages form input values.

\- Axios sends reservation data to the backend.

\- React components organize the UI.

\- Toast notifications show the result to users.



\## 7. Backend Explanation

Node.js and Express.js handle backend operations.



\- Express server handles incoming requests.

\- API routes manage reservation requests.

\- Controllers process reservation data.

\- Mongoose communicates with MongoDB.

\- Reservation information is stored in the database.



\## 8. API Details



\*\*Create Reservation\*\*



Method: POST



Endpoint:

`/api/v1/reservation/send`



Purpose:

Receives reservation information from the frontend and saves it in MongoDB.



\## 9. Database Structure



Database: MongoDB Atlas



Reservation information includes:

\- First Name

\- Last Name

\- Email

\- Phone

\- Date

\- Time



\## 10. Reservation Workflow



1\. User opens the website.

2\. User fills out the reservation form.

3\. React collects the information.

4\. Axios sends a POST request.

5\. Express backend receives the request.

6\. Backend saves information in MongoDB.

7\. User receives a success notification.



\## 11. How to Run the Project



\*\*Backend Terminal\*\*

```bash

cd backend

npm install

npm run dev

```



\*\*Frontend Terminal\*\*

```bash

cd frontend

npm install

npm run dev

```



Frontend: http://localhost:5173



Backend: http://localhost:4000



Make sure MongoDB environment variables are configured correctly.



\## 12. Future Enhancements

\- User authentication

\- Admin dashboard

\- Reservation management

\- Email confirmation

\- Online payment integration

\- Table availability checking



\## 13. My Learning

Through this project, I learned how to build a full-stack application using React, Node.js, Express.js and MongoDB. I also learned REST API integration, Axios, database connectivity and GitHub version control.

