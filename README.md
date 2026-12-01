# Advanced Digital Banking System – Frontend

A modern, responsive digital banking web application built with Next.js, TypeScript, Tailwind CSS, and Redux Toolkit. The application provides separate dashboards and banking services for Customers, Bank Staff, and Administrators.

## 🚀 Technologies Used

- Next.js 16 (App Router)
- TypeScript
- Tailwind CSS 4
- Redux Toolkit
- RTK Query
- Lucide React
- next-themes
- REST API Integration

## ✨ Features

### 🌐 Public Website
- Home Page
- About Us
- Banking Services
- Security Information
- Contact Us
- User Registration and Login

### 👤 Customer Dashboard
- Dashboard Overview
- Bank Account Management
- Money Transfer
- Transaction History
- Deposit and Withdrawal Requests
- Notifications
- Profile Management
- Change Password

### 🏦 Bank Staff Dashboard
- Staff Dashboard Overview
- Pending Banking Requests
- Deposit and Withdrawal Management
- Loan Review and Disbursement
- Transaction History
- Notifications
- Staff Profile and Verification
- Staff Settings

### 🛡️ Admin Dashboard
- Dashboard Analytics
- Customer Management
- Account Management
- Transaction Management
- Loan Management
- Card Management
- Staff Management
- Reports and Analytics
- Bank Settings

### 🎨 UI & UX
- Fully Responsive Design
- Light and Dark Mode
- Modern Banking Interface
- Reusable Components
- Role-Based Protected Routes
- User-Friendly Navigation

## 📁 Project Structure

```text
frontend/
├── public/
│   └── image/
├── src/
│   ├── app/
│   │   ├── (public)/
│   │   ├── (admin)/
│   │   ├── (customer)/
│   │   └── (staff)/
│   ├── components/
│   ├── redux/
│   │   ├── api/
│   │   ├── features/
│   │   └── store.ts
│   └── ...
├── .env.local
├── next.config.ts
├── package.json
└── tsconfig.json
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to Frontend

```bash
cd frontend
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env.local` file in the frontend root directory:

```env
NEXT_PUBLIC_API_URL=http://localhost:5002/api
```

For production, configure your deployed backend API URL.

### 5. Start Development Server

```bash
npm run dev
```

Open the application:

```text
http://localhost:3000
```

## 🏗️ Production Build

Build the application:

```bash
npm run build
```

Start the production server:

```bash
npm run start
```

## 🔗 Backend Integration

The frontend communicates with the Express.js backend through REST APIs.

**Local Backend API:**

```text
http://localhost:5002/api
```

**Production Backend API:**

```text
https://advanced-digital-banking-backend.vercel.app/api
```

Make sure the backend server and MongoDB connection are running before using the application locally.

## 🔐 Authentication & Authorization

- JWT-based authentication
- Authentication token management
- Role-based access control
- Protected routes
- Separate dashboards for Customers, Bank Staff, and Administrators

## 🌙 Theme Support

The application supports Light Mode and Dark Mode using `next