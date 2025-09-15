# Multi-Tenant SaaS HR System

This project is a multi-tenant SaaS HR system built with the following technologies:

-   **Frontend**: React 19, shadcn/ui, Tailwind CSS
-   **Backend**: Node.js, TypeScript, Express
-   **ORM**: Prisma
-   **Database**: MySQL
-   **Authentication**: JWT, bcrypt
-   **Containerization**: Docker

## Getting Started

### Prerequisites

-   Docker and Docker Compose

### Setup

1.  **Clone the repository:**

    ```bash
    git clone <repository-url>
    cd <repository-name>
    ```

2.  **Create a `.env` file:**

    Create a `.env` file in the root of the project by copying the example:

    ```bash
    cp .env.example .env
    ```

    You will need to create a `.env.example` file with the following content:
    ```
    MYSQL_ROOT_PASSWORD=supersecret
    MYSQL_DATABASE=hr_saas
    MYSQL_USER=user
    MYSQL_PASSWORD=password
    ```

3.  **Run the application:**

    ```bash
    docker-compose up --build
    ```

    The services will be available at the following URLs:

    -   **Frontend**: http://localhost:8080
    -   **Backend**: http://localhost:3001
    -   **Database**: localhost:3306

## Project Structure

-   `backend/`: Contains the Node.js/Express backend application.
-   `frontend/`: Contains the React frontend application.
-   `docker-compose.yml`: Defines the services, networks, and volumes for the application.
-   `.env`: Contains the environment variables for the application (not committed to git).
-   `README.md`: This file.
