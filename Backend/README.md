# MentorMatch Backend API

Production-grade REST API for the MentorMatch platform built with Node.js, Express, and MongoDB.

---

# Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Backend Architecture](#backend-architecture)
- [Project Structure](#project-structure)
- [Request Flow](#request-flow)
- [API Workflow](#api-workflow)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Running the Server](#running-the-server)
- [API Endpoints](#api-endpoints)
- [Error Handling](#error-handling)
- [Security](#security)
- [Contribution Workflow](#contribution-workflow)

---

# Overview

The MentorMatch Backend API powers the MentorMatch platform by managing authentication, mentorship sessions, payments, reviews, user profiles, and mentor-student interactions.

The backend follows a modular REST API architecture using Express.js and MongoDB, making the project scalable and maintainable for contributors.

---

# Features

- JWT-based authentication
- Role-based access control (Mentor/Student)
- Mentor discovery and filtering
- Session scheduling and management
- Payment processing workflow
- Review and rating system
- Skill matching system
- Protected API routes
- Input validation and error handling

---

# Tech Stack

| Technology | Purpose |
|------------|----------|
| Node.js | Runtime environment |
| Express.js | Backend framework |
| MongoDB | Database |
| Mongoose | ODM for MongoDB |
| JWT | Authentication |
| bcrypt | Password hashing |
| Zod | Request validation |

---

# Backend Architecture

The backend follows a layered architecture pattern:

```text
Client Request
      ↓
Routes Layer
      ↓
Middleware Layer
      ↓
Controllers Layer
      ↓
Models / Database Layer
      ↓
Response to Client
```

## Architecture Responsibilities

### Routes
Define API endpoints and connect requests to controllers.

### Middleware
Handle authentication, authorization, validation, and request processing.

### Controllers
Contain core business logic and API handling.

### Models
Manage MongoDB schemas and database operations.

### Utilities
Provide reusable helper functions such as JWT token generation.

---

# Project Structure

```text
Backend/
├── config/
│   └── db.js
│
├── controllers/
│   ├── auth.controller.js
│   ├── mentor.controller.js
│   ├── payments.controller.js
│   ├── reviews.controller.js
│   ├── session.controller.js
│   ├── skills.controller.js
│   └── user.controller.js
│
├── middleware/
│   └── auth.middleware.js
│
├── models/
│   ├── mentorSkills.model.js
│   ├── payment.model.js
│   ├── review.model.js
│   ├── Session.model.js
│   ├── skill.model.js
│   └── user.model.js
│
├── routes/
│   ├── auth.routes.js
│   ├── mentor.routes.js
│   ├── payments.routes.js
│   ├── reviews.routes.js
│   ├── session.routes.js
│   ├── skills.routes.js
│   └── user.routes.js
│
├── utils/
│   └── generateToken.js
│
├── .env.example
├── index.js
└── package.json
```

---

# Request Flow

The backend processes requests in the following order:

## 1. Client Sends Request

Example:

```http
POST /api/auth/login
```

## 2. Route Handles Request

The corresponding route file receives the request.

Example:

```js
router.post("/login", loginUser);
```

## 3. Middleware Executes

Authentication and validation middleware run before controller execution.

Example:

```js
authMiddleware
```

## 4. Controller Processes Logic

Controllers handle:
- request validation
- database interaction
- business logic
- response formatting

## 5. Database Interaction

Models interact with MongoDB using Mongoose schemas.

## 6. Response Returned

Example response:

```json
{
  "success": true,
  "message": "Login successful"
}
```

---

# API Workflow

## Authentication Workflow

```text
User Login Request
        ↓
Route Validation
        ↓
Password Verification
        ↓
JWT Token Generation
        ↓
Authenticated Response
```

---

## Session Booking Workflow

```text
Student Creates Session
        ↓
Session Stored in Database
        ↓
Mentor Receives Session
        ↓
Session Status Updated
        ↓
Payment Processing
```

---

## Review Workflow

```text
Completed Session
        ↓
Student Submits Review
        ↓
Review Stored
        ↓
Mentor Rating Updated
```

---

# Getting Started

## Prerequisites

- Node.js v18 or higher
- MongoDB v6 or higher

---

# Installation

## 1. Clone Repository

```bash
git clone <repository-url>
```

## 2. Navigate to Backend

```bash
cd Backend
```

## 3. Install Dependencies

```bash
npm install
```

## 4. Configure Environment Variables

Copy environment example file:

```bash
cp .env.example .env
```

---

# Environment Variables

Example `.env` configuration:

```env
PORT=4000
NODE_ENV=development
MONGO_URI=mongodb://localhost:27017/mentormatch
JWT_SECRET=your_secure_jwt_secret_key_here
```

---

# Running the Server

## Development Mode

```bash
npm run dev
```

## Production Mode

```bash
npm start
```

---

# API Endpoints

# Authentication

| Method | Endpoint | Description |
|--------|-----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login user |
| POST | `/api/auth/logout` | Logout user |

---

# Users

| Method | Endpoint | Description |
|--------|-----------|-------------|
| GET | `/api/user/me` | Get current user profile |
| PATCH | `/api/user/me` | Update current user |

---

# Mentors

| Method | Endpoint | Description |
|--------|-----------|-------------|
| GET | `/api/mentors` | Get all mentors |
| GET | `/api/mentors/carousel` | Get featured mentors |
| GET | `/api/mentors/:id` | Get mentor by ID |
| GET | `/api/mentors/skill/:skillId` | Get mentors by skill |

---

# Skills

| Method | Endpoint | Description |
|--------|-----------|-------------|
| GET | `/api/skills` | Get all skills |
| POST | `/api/skills` | Create new skill |
| GET | `/api/skills/mentor/:mentorId` | Get mentor skills |
| POST | `/api/skills/mentor/:id/skills` | Add mentor skills |
| DELETE | `/api/skills/mentor/:mentorId/skills/:skillId` | Remove mentor skill |

---

# Sessions

| Method | Endpoint | Description |
|--------|-----------|-------------|
| POST | `/api/sessions` | Create session |
| GET | `/api/sessions` | Get sessions |
| GET | `/api/sessions/:id` | Get session by ID |
| PATCH | `/api/sessions/:id/status` | Update session status |

---

# Payments

| Method | Endpoint | Description |
|--------|-----------|-------------|
| POST | `/api/payments` | Create payment |
| GET | `/api/payments/:id` | Get payment |
| PATCH | `/api/payments/:id/status` | Update payment status |
| GET | `/api/payments/session/:sessionId` | Get payments by session |

---

# Reviews

| Method | Endpoint | Description |
|--------|-----------|-------------|
| POST | `/api/reviews` | Create review |
| GET | `/api/reviews?mentor=:mentorId` | Get mentor reviews |
| GET | `/api/reviews/:id` | Get review by ID |

---

# Error Handling

The API follows a consistent error response structure:

```json
{
  "success": false,
  "message": "Error message here"
}
```

Example status codes:

| Status Code | Meaning |
|-------------|----------|
| 200 | Success |
| 201 | Resource Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 404 | Resource Not Found |
| 500 | Internal Server Error |

---

# Security

The backend includes several security mechanisms:

- JWT authentication
- Password hashing using bcrypt
- Protected environment variables
- CORS configuration
- Request validation using Zod
- Role-based authorization

---

# Contribution Workflow

## Recommended Contribution Steps

1. Fork the repository
2. Create a new branch
3. Make documentation improvements
4. Commit changes
5. Push branch
6. Create Pull Request

Example:

```bash
git checkout -b docs/backend-api-workflow-docs
```

---

# Author

Arsh Chauhan
