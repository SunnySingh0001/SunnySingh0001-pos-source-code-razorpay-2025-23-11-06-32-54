# POS System with Razorpay Integration

A full-stack Point of Sale (POS) application for managing retail operations, users, stores, inventory, orders, payments, subscriptions, and analytics. The project contains a Spring Boot REST API backend and a React + Vite frontend.

## Project Overview

The POS system is designed for multi-store retail operations. It provides role-based access, JWT authentication, inventory and order workflows, payment processing, refunds, subscription management, reporting, and dashboard analytics.

## Tech Stack

### Backend
- Java 17
- Spring Boot 3.5.3
- Spring Security and JWT
- Spring Data JPA and Hibernate
- MySQL
- Razorpay Java SDK
- Stripe Java SDK
- Spring Mail
- Maven
- Jib for container image builds

### Frontend
- React 19
- Vite
- Redux Toolkit
- React Router
- Axios
- Tailwind CSS
- Radix UI
- Recharts

## Key Features

- User registration and login with JWT authentication
- Role-based access for admin, store, and employee workflows
- Store, branch, category, product, and inventory management
- Customer and employee management
- Order creation and order status management
- Razorpay and Stripe payment integration
- Payment verification, failure handling, and refund workflows
- Subscription plans and subscription management
- Store, branch, shift, and admin analytics dashboards
- Email support for application workflows
- REST APIs for frontend integration

## Repository Structure

```text
z pos-source-code/
├── pos-backend/        # Spring Boot REST API
└── pos-frontend-vite/  # React + Vite application
```

## Backend Modules

The backend is organized into controllers, services, repositories, entities, DTOs, security configuration, payment integration, events, and exception handling.

Important API areas include:

- Authentication and users
- Stores and branches
- Categories and products
- Inventory and customers
- Orders and payments
- Refunds
- Subscription plans and subscriptions
- Shift, branch, store, and admin analytics

## Prerequisites

Install the following tools:

- Java 17 or later
- Maven (or use the included Maven wrapper)
- Node.js 18 or later
- npm
- MySQL 8
- Docker and Docker Compose (optional)

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/SunnySingh0001/SunnySingh0001-pos-source-code-razorpay-2025-23-11-06-32-54.git
cd SunnySingh0001-pos-source-code-razorpay-2025-23-11-06-32-54
```

### 2. Configure MySQL

Create a MySQL database, for example:

```sql
CREATE DATABASE pos;
```

### 3. Configure backend environment

Set the following environment variables or update `pos-backend/src/main/resources/application.yml`:

```text
DB_HOST=localhost
DB_PORT=3306
DB_NAME=pos
DB_USERNAME=<mysql-user>
DB_PASSWORD=<mysql-password>
```

For payment and email features, configure the required Razorpay, Stripe, Gemini, and SMTP values before running the application. Do not commit real secrets or API keys.

### 4. Run the backend

```bash
cd "z pos-source-code/pos-backend"
./mvnw spring-boot:run
```

On Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

The backend runs on `http://localhost:5000` by default.

### 5. Run the frontend

Open a new terminal:

```bash
cd "z pos-source-code/pos-frontend-vite"
npm install
npm run dev
```

The frontend uses Vite and connects to the backend at `http://localhost:5000`.

## Docker Support

The backend includes a Docker Compose configuration for MySQL and the application. Replace the placeholder image name and credentials before using it:

```bash
cd "z pos-source-code/pos-backend"
docker compose up
```

Important: review `docker-compose.yml` and never use production credentials or committed secrets in a shared repository.

## Security and Configuration Notes

- Keep JWT, database, SMTP, Razorpay, Stripe, and Gemini credentials out of source control.
- Use environment variables or a secret manager for deployment.
- Rotate any credentials that were previously committed.
- Restrict CORS and security settings appropriately for production.
- Replace development database credentials and default URLs before deployment.

## API and Application Flow

1. A user registers or signs in.
2. The backend authenticates the user and returns a JWT token.
3. Authenticated requests are sent with the token.
4. Authorized users manage stores, branches, products, inventory, customers, and orders.
5. Payment requests are processed through Razorpay or Stripe.
6. Payment events and refunds update the application workflow.
7. Analytics endpoints provide reporting data to dashboards.

## Interview Preparation

- Explain the difference between authentication and authorization.
- Describe the JWT login flow and protected API requests.
- Explain Spring Security configuration and role-based access.
- Discuss JPA entities, relationships, repositories, and database transactions.
- Explain the order, inventory, payment, and refund flow.
- Describe how Razorpay/Stripe payment verification should be secured.
- Discuss MySQL schema design, indexes, and performance considerations.
- Explain frontend state management using Redux Toolkit.
- Discuss API error handling and global exception handling.
- Mention how you would add tests, environment-specific configuration, logging, monitoring, and CI/CD.

## Future Improvements

- Add comprehensive unit and integration tests
- Add API documentation with Swagger/OpenAPI
- Move secrets to environment variables or a secret manager
- Add Dockerfiles and automated CI/CD pipelines
- Add centralized logging and monitoring
- Improve role permissions and security policies
- Add database migrations using Flyway or Liquibase
- Add pagination, filtering, and caching for large datasets

## Author

Sunny Singh

GitHub: [SunnySingh0001](https://github.com/SunnySingh0001)

## License

Add your chosen license information before publishing this project for reuse.
