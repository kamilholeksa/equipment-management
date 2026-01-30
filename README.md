# Equipment Management System

Fullstack application for managing equipment, service requests, and user assignments within an organization.

## Technologies used

- **Backend:** Java 21, Spring Boot 3, Spring Data JPA, Hibernate, MapStruct, Lombok
- **Frontend:** Angular 19, RxJS, Signals, Angular Material, Bootstrap
- **Database:** PostgreSQL
- **Containerization:** Docker, Docker Compose, Nginx
- **Security:** Spring Security, JWT
- **Testing:** JUnit 5, Mockito

## Main features

- Equipment management
- Service request management
- User management
- Transferring equipment between users
- Role-based access control
- Secure JWT-based authentication with token refreshing

## Requirements

**Option 1: Running with Docker (Recommended)**
- Docker & Docker Compose

**Option 2: Running locally**
- Java 21
- Node.js 22+
- PostgreSQL

## Running the application

### 1. Clone the repository
`git clone https://github.com/kamilholeksa/equipment-management.git`

### Option 1: Docker (Quick Start)
This is the fastest way to run the application. The database, backend, and frontend will be set up automatically with pre-configured credentials for demonstration purposes.

1. **Build and run containers:**
`docker-compose up --build`
*(This may take a few minutes the first time)*

2. **Access the application:**
   Open [http://localhost:4200](http://localhost:4200) in your browser.
   *(Note: The Docker version runs on port 80 via Nginx)*

---

### Option 2: Manual Setup (Local Development)

#### 1. Database configuration
Create a PostgreSQL database and configure connection settings in `src/main/resources/application-dev.properties`.

```aiignore
url: jdbc:postgresql://localhost:5432/<database_name>
username: <postgres_username>
password: <postgres_password>
```

#### 2. Start backend
`./mvnw spring-boot:run`

#### 3. Start frontend
Open a new terminal in the `frontend` directory and run:
```aiignore
npm install
ng serve
```

**Access the application:**
   Open [http://localhost:4200](http://localhost:4200) in your browser.

---

## Access & Test Users

You can log in using the username **admin** and password **admin**.
There are several test users with different roles in the application. All users have the same passwords as their usernames (e.g., user **anowak** has password **anowak**).

## Screenshots

![User's equipment page](screenshots/users_equipment.png)
*User's equipment page*

![All equipment list](screenshots/all_equipment.png)
*All equipment list*

![Equipment details](screenshots/equipment_details.png)
*Equipment details*

![Equipment transfers page](screenshots/transfers.png)
*Equipment transfers page*

![Service requests page](screenshots/service_request_list.png)
*Service requests page*

![Service request details](screenshots/service_request_details.png)
*Service request details*

![User management page](screenshots/users.png)
*User management page*

![User details](screenshots/user_details.png)
*User details*

![User's profile page](screenshots/users_profile.png)
*User's profile page*