# Student Attendance Management System - Backend

A comprehensive Node.js backend API for managing student attendance using QR codes and location-based verification.

## 🚀 Features

- **User Management**: Student and faculty registration/authentication
- **Course Management**: Create and manage courses with location tracking
- **QR Code Attendance**: Generate QR codes for class sessions
- **Location-based Verification**: Ensure attendance is marked from correct location
- **Analytics Dashboard**: Track attendance statistics and reports
- **Role-based Access Control**: Different permissions for students, faculty, and admins
- **File Upload**: Profile image management with Cloudinary integration

## 🛠️ Tech Stack

- **Runtime**: Node.js with ES6 modules
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (JSON Web Tokens)
- **File Upload**: Multer + Cloudinary
- **QR Code Generation**: qrcode library
- **Password Hashing**: bcryptjs
- **CORS**: Cross-origin resource sharing enabled

## 📋 Prerequisites

- Node.js (v14 or higher)
- MongoDB database
- Cloudinary account (for image uploads)

## 🔧 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   Create a `.env` file in the root directory with the following variables:
   ```env
   # Database
   MONGODB_URL=mongodb://localhost:27017
   DB_NAME=attendance_system
   
   # Server
   PORT=5000
   CORS_ORIGIN=http://localhost:3000
   
   # JWT
   ACCESS_TOKEN_SECRET=your_access_token_secret
   REFRESH_TOKEN_SECRET=your_refresh_token_secret
   ACCESS_TOKEN_EXPIRES_IN=15m
   REFRESH_TOKEN_EXPIRES_IN=7d
   
   # Cloudinary
   CLOUDINARY_CLOUD_NAME=your_cloud_name
   CLOUDINARY_API_KEY=your_api_key
   CLOUDINARY_API_SECRET=your_api_secret
   ```

4. **Start the server**
   ```bash
   # Development mode
   npm run dev
   
   # Production mode
   npm start
   ```

## 📚 API Endpoints

### Authentication
- `POST /api/v1/users/register` - Student registration
- `POST /api/v1/users/login` - User login
- `POST /api/v1/users/logout` - User logout
- `POST /api/v1/users/refresh-token` - Refresh access token

### Faculty Management
- `POST /api/v1/faculty/register` - Faculty registration
- `POST /api/v1/faculty/login` - Faculty login
- `GET /api/v1/faculty/profile` - Get faculty profile
- `PUT /api/v1/faculty/profile` - Update faculty profile

### Course Management
- `POST /api/v1/courses/create` - Create new course
- `GET /api/v1/courses` - Get all courses
- `GET /api/v1/courses/:id` - Get course by ID
- `PUT /api/v1/courses/:id` - Update course
- `DELETE /api/v1/courses/:id` - Delete course

### Attendance Management
- `POST /api/v1/attendance/generate-qr` - Generate QR code for class session
- `GET /api/v1/attendance/mark/:token` - Mark attendance via QR code

### Dashboard & Analytics
- `GET /api/v1/dashboard/stats` - Get dashboard statistics
- `GET /api/v1/analytics/attendance` - Get attendance analytics

### Admin Routes
- `GET /api/v1/admin/users` - Get all users
- `GET /api/v1/admin/faculty` - Get all faculty
- `POST /api/v1/admin/approve-faculty` - Approve faculty registration

## 🗄️ Database Models

### User Model
- Student ID, name, email, password
- Profile image, enrolled courses
- Role-based access (student/faculty)
- JWT token management

### Course Model
- Course name, code, faculty reference
- Location coordinates (latitude/longitude)
- Timestamps for creation/updates

### Attendance Model
- Student and class session references
- Marked timestamp
- Unique constraint to prevent duplicate attendance

### ClassSession Model
- Course reference, session details
- QR code generation and expiration
- Location verification

## 🔐 Security Features

- **Password Hashing**: bcryptjs for secure password storage
- **JWT Authentication**: Secure token-based authentication
- **Role-based Access**: Different permissions for different user types
- **CORS Protection**: Configurable cross-origin resource sharing
- **Input Validation**: Request validation and sanitization

## 📁 Project Structure

```
Backend/
├── src/
│   ├── controllers/     # Route handlers
│   ├── models/         # Database models
│   ├── routes/         # API routes
│   ├── middlewares/    # Custom middlewares
│   ├── utils/          # Utility functions
│   ├── db/            # Database configuration
│   ├── app.js         # Express app configuration
│   └── index.js       # Server entry point
├── public/            # Static files
├── package.json       # Dependencies and scripts
└── .env              # Environment variables
```

## 🚀 Getting Started

1. Ensure MongoDB is running on your system
2. Set up your Cloudinary account and get API credentials
3. Configure the `.env` file with your database and API credentials
4. Run `npm install` to install dependencies
5. Start the development server with `npm run dev`
6. The API will be available at `http://localhost:5000`

## 📝 Scripts

- `npm start` - Start production server
- `npm run dev` - Start development server with nodemon

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## 📄 License

This project is licensed under the ISC License.

## 🆘 Support

For support and questions, please contact the development team or create an issue in the repository.
