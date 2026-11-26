# 🎉 Event Planner

A full-stack event hall booking and management platform built as a **TypeScript monorepo**. It connects hall owners with customers through dedicated applications for managing venues, discovering halls, handling reservations, and communicating.

**Landing Page Design:**
[View Event Planner UI Design on Figma](https://www.figma.com/make/9zPP0HcOlqZEs1MfkmVVrk/Eventat-App-UI-Design?p=f&fullscreen=1)

![Node](https://img.shields.io/badge/node-%3E%3D20-339933?logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-workspace-F69220?logo=pnpm&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)

## 📑 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [User Roles](#-user-roles)
- [Tech Stack](#-tech-stack)
- [UI Design](#-ui-design)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [Available Scripts](#-available-scripts)
- [Running with Docker](#-running-with-docker)
- [API Documentation](#-api-documentation)
- [Contributing](#-contributing)
- [Authors](#-authors)

## 📖 Overview

**Event Planner** is a full-stack event hall booking and management platform designed to connect hall owners with customers looking for the perfect venue for their events.

The platform provides a centralized marketplace where hall owners can showcase their venues, manage bookings, communicate with customers, and keep track of their reservations.

On the other hand, customers can explore available halls, compare prices and availability, choose suitable booking dates, make reservations, and communicate directly with hall owners before confirming their bookings.

The system supports three main user roles: **Admin, Client (Hall Owner), and Customer**, each with dedicated interfaces and functionalities tailored to their needs.

Built using a **TypeScript Monorepo architecture**, the project consists of a RESTful API, an admin dashboard, and two separate client-facing applications.

### Platform Applications

| Application | Description |
|---|---|
| `apps/api` | Backend REST API responsible for authentication, business logic, booking management, and data handling. |
| `apps/admin` | Admin dashboard for managing users and overseeing platform operations. |
| `apps/client` | Hall Owner application that allows venue owners to manage their hall profiles, publish hall details, set prices and available booking dates, manage reservations, view customer bookings, and communicate with customers through messaging. |
| `apps/customer` | Customer application that allows users to browse available halls, compare prices and availability, choose suitable booking dates, make reservations, and communicate directly with hall owners through messaging. |

The platform aims to simplify the hall booking process by providing an integrated environment for venue discovery, reservation management, and direct communication between hall owners and customers.

## ✨ Features

- 🔐 JWT-based authentication with hashed passwords.
- 👤 Role-based access control (Admin / Hall Owner / Customer).
- 🏛️ Hall profile creation and management.
- 📅 Hall availability and booking date management.
- 📝 Reservation management for hall owners.
- 🔎 Hall discovery and browsing for customers.
- 💬 Direct messaging between hall owners and customers.
- 🖼️ Image uploads via Cloudinary.
- ✅ Request validation using Zod.
- 🌍 Multi-language support (i18n) in the admin dashboard.
- 🐳 Docker support for individual applications.
- 🧪 Postman collection for API testing.
- 📦 Monorepo architecture with pnpm workspaces.

## 👥 User Roles

### 1. Admin

The administrator oversees and manages the platform, including user management and platform operations.

### 2. Client (Hall Owner)

Hall owners can:

- Create and manage their hall profiles.
- Upload hall images and publish hall details.
- Set hall prices and booking information.
- Manage available booking dates.
- View customer reservations.
- Manage incoming booking requests.
- Communicate directly with customers.
- Access their dedicated dashboard.

### 3. Customer

Customers can:

- Browse available event halls.
- View hall details, images, and prices.
- Check available booking dates.
- Choose suitable halls and booking dates.
- Make reservations.
- Communicate directly with hall owners.
- Track their bookings.

## 🛠 Tech Stack

### Backend (`apps/api`)

- Node.js
- TypeScript
- Express-style routing with middleware and service layers.
- JSON Web Tokens (`jsonwebtoken`).
- `bcrypt` for password hashing.
- Zod for request validation.
- Multer and Cloudinary for file uploads.
- MongoDB for database management.

### Admin Dashboard (`apps/admin`)

- React
- TypeScript
- Vite
- Zustand for state management.
- Axios for API communication.
- Nginx for production serving.

### Client / Customer Applications

- Separate applications for hall owners and customers.
- Dedicated interfaces and workflows based on user roles.

### Tooling & DevOps

- pnpm workspaces
- Docker
- Postman
- GitHub

## 🎨 UI Design

The landing page UI design was created using Figma.

**Landing Page Design:**

[View Event Planner UI Design on Figma](https://www.figma.com/make/9zPP0HcOlqZEs1MfkmVVrk/Eventat-App-UI-Design?p=f&fullscreen=1)

## 📂 Project Structure

```text
Event-Planner/
├── .github/                  # GitHub workflows & configuration
├── apps/
│   ├── api/                  # Backend REST API
│   │   ├── postman/          # Postman collection
│   │   └── src/
│   │       ├── enums/
│   │       ├── interfaces/
│   │       ├── middlewares/
│   │       ├── models/
│   │       ├── routes/
│   │       ├── services/
│   │       ├── validation/
│   │       └── index.ts
│   ├── admin/                # Admin dashboard (React + Vite)
│   │   └── src/
│   │       ├── api/
│   │       ├── components/
│   │       ├── hooks/
│   │       ├── layout/
│   │       ├── locales/
│   │       ├── pages/
│   │       ├── providers/
│   │       ├── router/
│   │       ├── services/
│   │       ├── store/
│   │       └── types/
│   ├── client/               # Hall Owner application
│   └── customer/             # Customer application
├── Dockerfile.admin
├── Dockerfile.api
├── Dockerfile.customer
├── package.json
├── pnpm-workspace.yaml
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v20 or higher.
- [pnpm](https://pnpm.io/installation).
- [MongoDB](https://www.mongodb.com/) running locally or a cloud database connection.
- A [Cloudinary](https://cloudinary.com/) account for image uploads.

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/aseelnour/Event-Planner.git
cd Event-Planner
```

**2. Install dependencies**

```bash
pnpm install
```

**3. Configure environment variables**

Create an environment file for the API based on the provided example:

```bash
cp apps/api/.env.example apps/api/.env
```

Configure the required environment variables.

**4. Start the applications**

Run each application in a separate terminal:

```bash
pnpm dev:api
```

```bash
pnpm dev:admin
```

```bash
pnpm dev:client
```

```bash
pnpm dev:customer
```

## 🔑 Environment Variables

Configure the API environment variables in `apps/api/.env`.

Example:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

For the admin dashboard, configure the API URL in `apps/admin/.env`:

```env
VITE_API_URL=http://localhost:5000
```

> ⚠️ Never commit real credentials or secrets to version control. Keep `.env` files out of the repository.

## 📜 Available Scripts

Run the following commands from the repository root:

| Command | Description |
|---|---|
| `pnpm dev:api` | Start the API in development mode. |
| `pnpm dev:admin` | Start the admin dashboard. |
| `pnpm dev:client` | Start the client application. |
| `pnpm dev:customer` | Start the customer application. |
| `pnpm build` | Build all applications. |
| `pnpm build:api` | Build the API only. |

## 🐳 Running with Docker

Each application has its own Dockerfile.

**Build the API:**

```bash
docker build -f Dockerfile.api -t event-planner-api .
```

**Build the Admin Dashboard:**

```bash
docker build -f Dockerfile.admin -t event-planner-admin .
```

**Build the Customer Application:**

```bash
docker build -f Dockerfile.customer -t event-planner-customer .
```

Run a container, for example:

```bash
docker run -p 5000:5000 --env-file apps/api/.env event-planner-api
```

## 📬 API Documentation

A ready-to-use Postman collection is available in [`apps/api/postman`](apps/api/postman).

Import the collection into Postman and configure the base URL to point to your running API instance to test the available endpoints.

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Commit your changes:

   ```bash
   git commit -m "feat: add your feature"
   ```

4. Push the branch:

   ```bash
   git push origin feature/your-feature
   ```

5. Open a Pull Request.

## 👥 Authors

**Event Planner** was developed collaboratively as part of a team at a software development company during a practical training experience.

The project provided an opportunity to collaborate in a professional team environment, apply full-stack development concepts, and gain hands-on experience with modern software development tools, workflows, and team collaboration practices.

**Team Member:**
- An exceptional team worked on this project, with members in various roles, supported by a mentor.
