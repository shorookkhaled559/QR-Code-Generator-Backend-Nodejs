# QR Code Generator - Backend

## Overview

This is the backend service for the QR Code Generator system. It powers the logic for secure attendance tracking through QR code scanning. Built with Node.js, Express, and MongoDB, this API enables instructors to create lectures with time-limited QR codes, validate student check-ins via GPS and device fingerprinting, and export attendance data in Excel format.

Frontend Repo: [QR-Code-Generator-Frontend-React](https://github.com/shrookkhaled2003/QR-Code-Generator-Frontend-React)  
Live App: [qrattendancefy.netlify.app](https://qrattendancefy.netlify.app/)

## Key Functionalities

- Instructor Registration & Login with hashed passwords and JWT authentication
- QR Code Generation that includes lecture ID and expiration timestamp
- GPS Validation between instructor and student location
- Browser Fingerprinting to prevent duplicate check-ins
- Attendance Recording for valid students
- Excel Export for attendance data (per lecture or all lectures)
- Instructor Dashboard API with lectures & attendance stats

## How It Works

1. Instructor creates a lecture → backend generates a QR code with lecture ID and expiry.
2. Frontend sends:
   - Student GPS location
   - Instructor location 
   - Device fingerprint
3. Backend validates:
   - Distance between student and instructor
   - QR expiry time
   - Whether the fingerprint has already been used
4. If valid: Attendance is saved and can later be exported.

## Technologies Used

- Node.js: Backend runtime
- Express.js: Server framework
- MongoDB + Mongoose: Database and ODM
- JWT: Authentication
- Bcrypt: Password hashing
- QRCode: QR code generation
- ExcelJS: Excel file creation
- dotenv: Environment variable handling
- CORS: Cross-Origin Resource Sharing

## Project Structure

- `server.js`: Entry point of the backend server
- `routes/`: Contains route definitions for instructors, lectures, and attendance
- `controllers/`: Business logic for handling requests
- `models/`: Mongoose schemas for database collections
- `middleware/`: Authentication, error handling, and location validation logic
- `utils/`: Utility functions like QR generation, Excel creation, and fingerprint checking

## Setup Instructions

1. Clone the repo
2. Run `npm install`
3. Create a `.env` file and add your MongoDB URI and JWT secret
4. Run `npm start` or `nodemon`

## Environment Variables

- `PORT`: Port number for server
- `MONGO_URI`: MongoDB connection string
- `JWT_SECRET`: Secret key for token generation

## License

This project is open source and available under the MIT License.
 

##  Future Improvements

- Add password protection for each section to prevent unauthorized access.
- Enhance location verification to reduce GPS spoofing and ensure accurate attendance tracking.


##  Acknowledgements

- [Express](https://expressjs.com/) – Web framework for Node.js
- [MongoDB](https://www.mongodb.com/) – NoSQL database
- [JWT](https://jwt.io/) – JSON Web Token for authentication
- [ExcelJS](https://github.com/exceljs/exceljs) – For generating Excel attendance reports
- [QRCode](https://www.npmjs.com/package/qrcode) – For generating QR codes
- [Railway](https://railway.app/) – For server deployment
