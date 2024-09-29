# Overbeck Volunteer Management System

A comprehensive web application for managing volunteers at the Overbeck Museum. The system provides role-based access for both administrators and volunteers, featuring volunteer registration, time slot management, application approval workflows, and automated email notifications.

## 🏛️ Project Overview

The Overbeck Volunteer Management System is designed to streamline volunteer coordination at the Overbeck Museum. It consists of a React/Next.js frontend and a Node.js/Express backend with Firebase integration for data storage and authentication.

### Key Features

- **Volunteer Registration & Management**: Self-service volunteer signup with admin approval workflow
- **Time Slot Management**: Volunteers can apply for available time slots, admins can assign and manage schedules  
- **Application Processing**: Comprehensive application review system with approval/rejection capabilities
- **Email Notifications**: Automated email alerts for applications, approvals, and status updates
- **Role-Based Access**: Separate dashboards and permissions for volunteers and administrators
- **Calendar Integration**: Visual calendar interface for schedule management
- **Real-time Updates**: Dynamic status updates and notifications

## 🏗️ Architecture

### Client (Frontend)
- **Framework**: Next.js 14 with React 18
- **Authentication**: NextAuth.js for session management
- **Styling**: Tailwind CSS with custom components
- **State Management**: React hooks and context
- **Calendar**: React Big Calendar for schedule visualization
- **Type Safety**: TypeScript throughout

### Server (Backend)  
- **Framework**: Express.js with Node.js
- **Database**: Firebase Firestore for data persistence
- **Authentication**: Firebase Admin SDK
- **Email Service**: Nodemailer for automated notifications
- **Security**: bcrypt for password hashing, CORS enabled

## 📁 Project Structure

```
Overbeck/
├── client/                 # Next.js Frontend Application
│   ├── app/
│   │   ├── components/     # Reusable UI components
│   │   │   ├── addAdmin/   # Admin management
│   │   │   ├── adminAppointment/ # Schedule management
│   │   │   ├── calendar/   # Calendar views
│   │   │   ├── loginForm/  # Authentication forms
│   │   │   ├── newApplication/ # Application processing
│   │   │   ├── newVolunteer/   # Volunteer management
│   │   │   └── ...
│   │   ├── admin/          # Admin dashboard pages
│   │   ├── volunteer/      # Volunteer dashboard pages
│   │   └── utils/          # API utilities and Firebase config
│   └── pages/api/          # API routes and NextAuth config
└── server/                 # Express.js Backend API
    └── src/
        ├── controllers/    # Request handlers
        ├── models/         # Data models (Volunteer, Application, Admin)
        ├── routes/         # API route definitions
        ├── services/       # External services (Firebase, Email)
        └── middleware/     # Authentication middleware
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn package manager
- Firebase project with Firestore enabled
- Email service credentials (for notifications)

### Installation

#### 1. Clone the repository
```bash
git clone 
cd Overbeck
```

#### 2. Set up the Server
```bash
cd server
npm install

# Configure your environment variables:
# - Firebase service account credentials
# - Email service configuration  
# - Database connection settings
```

#### 3. Set up the Client  
```bash
cd ../client
npm install

# Configure your environment variables:
# - NEXT_PUBLIC_BACKEND_URL
# - NEXTAUTH_SECRET
# - Firebase config
```

#### 4. Start the applications
```bash
# Terminal 1 - Start the server
cd server
npm start

# Terminal 2 - Start the client
cd client  
npm run dev
```

The application will be available at:
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:3000/api (or configured port)

## 🔑 Key Functionality

### For Volunteers
- **Registration**: Create account with personal information
- **Dashboard**: View application status and approved time slots
- **Apply for Time Slots**: Submit applications for available volunteer shifts
- **Track Applications**: Monitor pending and approved applications
- **Profile Management**: Update personal information

### For Administrators  
- **Volunteer Management**: Review and approve/reject volunteer registrations
- **Application Processing**: Handle time slot applications with notes
- **Schedule Management**: Assign volunteers to specific time slots
- **Admin Creation**: Add new administrators to the system
- **Calendar View**: Visualize volunteer schedules and assignments
- **Email Notifications**: Automated communication with volunteers

### Core Models

#### Volunteer
- Personal information (name, email)
- Account status (Pending, Approved, Rejected)
- Application history and assignments

#### Application  
- Time slot requests with date/time details
- Status tracking (Pending, Approved, Rejected)
- Admin notes and volunteer information
- Automatic email notifications

#### Admin
- Administrative privileges and access
- Application management capabilities
- Volunteer oversight and communication

## 🔧 API Endpoints

### Authentication Routes (`/api/auth`)
- `POST /volunteer-register` - Volunteer registration
- `POST /admin-register` - Admin registration  
- `POST /signin` - User authentication

### Volunteer Routes (`/api/volunteer`)
- `POST /apply-for-time-slot` - Submit time slot application
- `GET /applied-time-slots/:email` - Get pending applications
- `GET /my-time-slots/:email` - Get approved time slots

### Admin Routes (`/api/admin`)
- `POST /verify-time-slot-application` - Approve/reject applications
- `POST /verify-new-volunteer-application` - Approve/reject volunteers
- `GET /pending-volunteers` - Get pending volunteer registrations
- `GET /approved-volunteers` - Get approved volunteers
- `PUT /update-application` - Modify application details
- `DELETE /delete-application` - Remove applications

## 📧 Email Notifications

The system includes automated email notifications for:
- **New Volunteer Registration**: Alerts admins of new signups
- **New Time Slot Application**: Notifies admins of volunteer applications
- **Application Approval**: Confirms approved time slots to volunteers
- **Application Rejection**: Notifies volunteers with rejection reasons
- **Account Status Changes**: Updates volunteers on account approval/rejection
- **New Admin Assignment**: Welcomes new administrators


## 📄 License

This project is licensed under the ISC License 
