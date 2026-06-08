# SaleInsure - Sales Activity Tracking System

A full-stack, enterprise-ready web application designed for tracking sales activities, pipeline progress, and team performance metrics.

---

## 🚀 Key Features

* **Secure Authentication**: Robust user registration, login, and JWT (JSON Web Token) authentication.
* **Sales Pipeline Management**: Interactive dashboard to track leads, deals, pipelines, and conversions.
* **Activity & Feed Tracking**: Live activity logging and feed tracking for team members.
* **Analytics & Performance**: Interactive charts and performance analysis powered by Recharts.
* **Attachment Support**: Support for uploading and managing files/images related to sales activities.
* **Docker Containerization**: Entire stack configured to run via a single Docker Compose command.

---

## 🛠️ Technology Stack

### Frontend
* **Core**: React 19, Vite (Fast build tool)
* **Styling**: Tailwind CSS v4, PostCSS
* **Routing**: React Router DOM (v7)
* **Charts**: Recharts (Interactive metrics & analytics visualization)
* **Icons**: Lucide React
* **HTTP Client**: Axios (API communication)

### Backend
* **Core**: Java 17, Spring Boot 3.2.5
* **Security**: Spring Security (Role-based authorization & JWT authentication)
* **Database Access**: Spring Data JPA (Hibernate)
* **Database**: MySQL 8.0
* **Other Tools**: Lombok (Boilerplate reduction), Jakarta Validation

---

## 📁 Project Structure

```text
Sale-App/
├── backend/                  # Spring Boot Java Backend
│   ├── src/                  # Source files (Controllers, Services, Models, Repositories)
│   ├── pom.xml               # Maven configuration
│   └── Dockerfile            # Container definition for backend
├── frontend/                 # Vite & React Frontend
│   ├── src/                  # Components, Pages, State, and Styles
│   ├── package.json          # Node dependencies & scripts
│   └── Dockerfile            # Nginx-based frontend serving container
├── docker-compose.yml        # Docker compose recipe for local development
└── README.md                 # Project documentation
```

---

## 🚦 Getting Started

### Prerequisites
* **Docker** & **Docker Compose** (Recommended)
* OR **Node.js (v18+)**, **Java JDK 17**, **Maven**, and **MySQL 8.0** installed locally.

---

### Option 1: Running with Docker (Recommended & Easiest)

To spin up the entire application stack (Frontend, Backend, and Database) with a single command:

1. Clone the repository and navigate to the project directory:
   ```bash
   cd Sale-App
   ```
2. Build and start the containers:
   ```bash
   docker-compose up --build
   ```
3. Once running, access the services:
   * **Frontend Application**: [http://localhost:9001](http://localhost:9001)
   * **Backend REST API**: [http://localhost:8080](http://localhost:8080)
   * **Database**: `localhost:3306` (Database: `sales_tracker`)

---

### Option 2: Running Locally (Manual Setup)

If you prefer to run services individually without Docker:

#### 1. Setup the Database
* Create a MySQL database named `sales_tracker`.
* Make sure MySQL is running on port `3306` (or adjust configurations in `backend/src/main/resources/application.properties`).

#### 2. Start the Backend
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Build and run the Spring Boot application:
   ```bash
   mvn spring-boot:run
   ```
   The API server will start on [http://localhost:8080](http://localhost:8080).

#### 3. Start the Frontend
1. Navigate to the frontend directory:
   ```bash
   cd ../frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the Vite development server:
   ```bash
   npm run dev
   ```
   The web application will start on [http://localhost:5173](http://localhost:5173) (or the port specified by Vite).
