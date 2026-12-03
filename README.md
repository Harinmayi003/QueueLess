# QueueLess – Smart Queue Management System

**QueueLess** is a full-stack web-based smart queue management system designed to reduce customer waiting time and simplify queue handling through digital technology.

Customers can join queues online, receive digital appointment tickets, and track their queue status. Administrators can efficiently manage customer flow through a dedicated dashboard.

## 🌐 Live Application

- **Live Website:** https://queueless-qdmnwbrnh-harinmayi003.vercel.app
- **Backend API:** https://queueless-fomy.onrender.com/api/queue
- **GitHub Repository:** https://github.com/Harinmayi003/QueueLess

## Features

### Customer Portal
- Join a queue by entering a name.
- Receive a unique digital token number.
- View current queue position.
- Check estimated waiting time.
- Track ticket status.
- Join another queue after completing a service.

### Admin Dashboard
- View customer queue details.
- Monitor waiting, serving, completed, and skipped customers.
- Call the next customer.
- Skip the next customer.
- Mark services as completed.
- View queue statistics.
- Receive automatically synchronized queue updates.

### Additional Features
- Customer input validation.
- Confirmation prompts for administrative actions.
- Responsive user interface.
- Status indicators for different queue stages.
- Automatic frontend-backend synchronization.
- Persistent PostgreSQL database storage.

## Tech Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| JavaScript | Application logic |
| HTML5 | Structure |
| CSS3 | Styling |
| Vite | Frontend build tool |
| Java 21 | Backend development |
| Spring Boot | REST API development |
| Spring Data JPA | Database operations |
| PostgreSQL | Relational database |
| Neon | Cloud database hosting |
| Docker | Backend containerization |
| Render | Backend deployment |
| Vercel | Frontend deployment |
| Git & GitHub | Version control |

## Deployment Architecture

QueueLess uses a three-part deployment architecture:

1. **Frontend:** React application hosted on Vercel.

Backend: Spring Boot REST API hosted on Render using Docker.

Database: PostgreSQL database hosted on Neon.

The React frontend communicates with the Spring Boot backend through REST APIs. The backend stores and retrieves queue information from the Neon PostgreSQL database.

Project Structure

QueueLess/
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
├── queueless/
│   ├── src/
│   ├── pom.xml
│   ├── mvnw
│   └── Dockerfile
│
├── screenshots/
│   ├── customer-portal.png
│   ├── digital-ticket.png
│   └── admin-dashboard.png
│
├── README.md
└── .gitignore

API Endpoints

Production Base URL:

https://queueless-fomy.onrender.com

Method

Endpoint

Description

GET

/api/queue

Retrieve queue details

POST

/api/queue/join

Add a customer to the queue

POST

/api/queue/call-next

Call the next waiting customer

POST

/api/queue/skip-next

Skip the next waiting customer

POST

/api/queue/complete

Complete the serving customer

Application Screenshots

1. Customer Portal

Users can enter their name and join the queue digitally.



2. Digital Ticket

Customers receive a digital ticket displaying their token number, queue position, and estimated waiting time.



3. Admin Dashboard

Administrators can monitor queue statistics, call the next customer, skip customers, and complete services.



Getting Started – Run Locally

Prerequisites

Java Development Kit (JDK 21)

Node.js and npm

PostgreSQL

Git

IntelliJ IDEA or another Java IDE

1. Clone the Repository

git clone https://github.com/Harinmayi003/QueueLess.git

cd QueueLess

2. Run the Backend

Open the queueless folder.

Configure your database credentials using environment variables:

DATABASE_URL
DB_USERNAME
DB_PASSWORD

Run the Spring Boot application:

Windows:

.\mvnw.cmd spring-boot:run

The backend runs at:

http://localhost:8081

3. Run the Frontend

Open a new terminal:

cd frontend

Install dependencies:

npm install

Configure the frontend environment variable:

VITE_API_URL=http://localhost:8081

Start the development server:

npm run dev

Open the local URL displayed in your terminal, usually:

http://localhost:5173

How It Works

A customer enters their name and joins the queue.

The system generates a unique token number.

The customer receives a digital appointment ticket.

Queue position and estimated waiting time are displayed.

The administrator manages the queue through the dashboard.

Queue updates are synchronized between the customer portal and admin dashboard.

Project Objective

The objective of QueueLess is to digitize traditional queue management, reduce unnecessary waiting, improve customer convenience, and simplify administrative queue handling.

Future Enhancements

SMS and email notifications.

QR-code-based appointment tickets.

Advanced queue analytics.

Multiple service counters.

Appointment scheduling.

QueueLess – Making queues simpler, smarter, and more efficient.
