# 🛠 Developer Setup Guide

This guide helps contributors set up the Ment2Be project locally for development.

---

# 📌 Tech Stack

## Frontend

- React
- Vite
- Tailwind CSS

## Backend

- Node.js
- Express.js
- MongoDB

---

# 📂 Repository Structure

```bash
MENT2BE/
│
├── Backend/
├── Frontend/
└── docs/
```

---

# 🚀 Backend Setup

## 1. Navigate to Backend

```bash
cd Backend
```

## 2. Install Dependencies

```bash
npm install
```

## 3. Configure Environment Variables

Create a `.env` file using the provided example:

```bash
cp .env.example .env
```

Add the required environment variables.

## 4. Start Development Server

```bash
npm run dev
```

Backend runs using:

- Express.js
- MongoDB
- Socket.IO

---

# 💻 Frontend Setup

## 1. Navigate to Frontend

```bash
cd Frontend
```

## 2. Install Dependencies

```bash
npm install
```

## 3. Configure Environment Variables

Create the environment file if required:

```bash
cp .env.example .env
```

## 4. Start Frontend Development Server

```bash
npm run dev
```

Frontend uses:

- React
- Vite
- React Router
- Tailwind CSS

---

# 🔄 Typical Development Workflow

1. Start MongoDB
2. Run backend server
3. Run frontend server
4. Open the frontend application in browser
5. Test API communication locally

---

# 🧪 Recommended Development Practices

- Keep dependencies updated
- Avoid committing secrets
- Write clean and modular code
- Test features before creating PRs
- Follow repository naming conventions

---

# 🐛 Troubleshooting

## Dependency Issues

```bash
npm install
```

## Clear Node Modules

```bash
rm -rf node_modules
npm install
```

## Port Conflicts

Ensure backend and frontend ports are not already in use.

---

# 📚 Additional Notes

- Follow contribution guidelines before opening PRs
- Keep documentation beginner-friendly
- Maintain formatting consistency across files

