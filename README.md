
## Features
- React frontend using Vite
- Node.js backend with Express
- PostgreSQL database
- Product listing
- Product likes
- Product reviews
- Contact form

## Setup Instructions

### 1. Database Setup
- Install PostgreSQL
- Create DB:
  CREATE DATABASE training_db;
- Run schema.sql

### 2. Backend Setup
cd backend
npm install
npm run dev

Runs on: http://localhost:5000

### 3. Frontend Setup
cd frontend
npm install
npm run dev

Runs on: http://localhost:3000

## API Endpoints

GET    /api/products
POST   /api/products/like/:id
POST   /api/reviews
POST   /api/contacts
