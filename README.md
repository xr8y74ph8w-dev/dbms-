# ✈️ Aurelia Air – Airline Reservation & Flight Management System

Aurelia Air is a full-stack airline reservation and flight management website designed to simplify flight search, passenger booking, seat selection, ticket management, and airline administration.

The system provides a user-friendly flight booking experience along with an admin dashboard for managing flights, passengers, bookings, payments, and other airline operations.

## 🌟 Features

### User Features
- User registration and login with JWT authentication
- Search flights by source, destination, and travel date
- View flight schedules, fares, and availability
- Filter and sort available flights
- Interactive seat selection
- Select cabin class and meal preferences
- Book flights for multiple passengers
- Generate booking confirmation with unique PNR
- View and manage personal bookings
- Track flight status
- View user dashboard and booking statistics
- Secure online booking and payment workflow

### Admin Features
- Admin authentication and dashboard
- Add, update, and delete flights
- Manage passenger records
- View and manage bookings
- Monitor payment records
- Manage baggage information
- Manage aircraft and airport information
- Manage flight crew assignments
- View airline statistics and operational data

### Live Link: https://airline-reservation-flight-manageme.vercel.app/

### Database Features
- Relational database design
- Primary and foreign key constraints
- Data integrity and relationships
- SQL joins and aggregate queries
- Database views
- Stored procedures
- Triggers for seat availability management
- Transaction-based booking operations

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Vite | Frontend build tool |
| CSS | Styling and responsive UI |
| Lucide React | Icons |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MySQL / TiDB | Relational database |
| mysql2 | Database connectivity |
| JWT | Authentication |
| bcrypt | Password hashing |
| Leaflet | Flight tracking map |
| Railway / Render | Backend deployment |
| TiDB Cloud | Cloud database |

## 🏗️ System Architecture

The application follows a three-tier architecture:

1. **Presentation Layer:** React frontend for user and admin interaction.
2. **Application Layer:** Node.js and Express backend for business logic, authentication, and API processing.
3. **Database Layer:** MySQL-compatible TiDB database for storing and managing airline data.

The frontend communicates with the backend through REST APIs, and the backend performs database operations using the MySQL connection pool.

## 📂 Project Structure

```text
Aurelia-Air/
│
├── airline-frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── assets/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── .env
│   ├── package.json
│   └── vite.config.js
│
├── airline-backend/
│   ├── config/
│   ├── middleware/
│   ├── routes/
│   ├── controllers/
│   ├── .env
│   ├── package.json
│   └── server.js
│
├── database/
│   └── aurelia_air.sql
│
└── README.md
```


## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/lakshaylokeshsoni-ui/DBMS-CAPSTONE
```

Navigate to the project directory:

```bash
cd Aurelia-Air
```

### 2. Setup the Backend

```bash
cd airline-backend
npm install
```

Create a `.env` file in the backend folder:

```env
PORT=5000

DB_HOST=your_database_host
DB_PORT=3306
DB_USER=your_database_username
DB_PASSWORD=your_database_password
DB_NAME=aurelia_air

JWT_SECRET=your_secure_jwt_secret
```

Configure the database credentials according to your MySQL or TiDB database.

Start the backend server:

```bash
npm run dev
```

If your project does not have a development script, use:

```bash
node server.js
```

### 3. Setup the Database

- Create a MySQL or TiDB database named `aurelia_air`.
- Import the SQL database script into your database.
- Ensure all required tables, relationships, views, triggers, and stored procedures are created.
- Configure the database connection details in the backend `.env` file.

### 4. Setup the Frontend

Open a new terminal:

```bash
cd airline-frontend
npm install
```

Create a `.env` file in the frontend folder:

```env
VITE_API_URL=http://localhost:5000
```

Start the frontend development server:

```bash
npm run dev
```

Open the local URL provided by Vite, usually:

```text
http://localhost:5173
```

## 🌐 Deployment

The backend is deployed on Render:

**Backend URL:**  
https://airline-reservation-flight-management.onrender.com/

The application uses a cloud-hosted TiDB database for persistent data storage.

For frontend deployment, configure the environment variable:

```env
VITE_API_URL=https://airline-reservation-flight-management.onrender.com
```

Deploy the frontend using a suitable hosting platform such as Vercel or Netlify.

Make sure the backend CORS configuration allows requests from the deployed frontend domain.

## 🔌 API Endpoints

The backend exposes REST APIs for different application modules.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate user or admin |
| GET | `/api/flights` | Retrieve available flights |
| GET | `/api/airports` | Retrieve airport information |
| GET | `/api/flights/:flightId/seats` | Retrieve flight seat availability |
| POST | `/api/bookings` | Create a flight booking |
| GET | `/api/bookings/:pnr` | Retrieve booking details |
| POST | `/api/payments` | Process booking payment |
| GET | `/api/user/dashboard` | Retrieve user dashboard data |

Additional protected endpoints are available for admin flight management, passenger management, booking management, payments, baggage, and flight tracking.

## 🔐 Authentication and Security

- JWT-based authentication
- Password hashing
- Role-based access control
- Protected user and admin routes
- Authentication middleware
- Admin authorization middleware
- Environment variables for sensitive configuration
- Database queries using parameterized statements

## 🗄️ Database Modules

The database manages the following major entities:

- Users
- Passengers
- Flights
- Airports
- Bookings
- Booking Passengers
- Flight Seats
- Tickets
- Payments
- Baggage
- Aircraft
- Flight Crew

The database is designed to maintain relationships between airline entities and support efficient booking, payment, and flight management operations.

## 🎯 Project Objectives

- Develop a complete airline reservation system.
- Implement efficient flight search and booking functionality.
- Maintain passenger and reservation records.
- Demonstrate relational database concepts.
- Implement SQL queries, joins, views, triggers, and stored procedures.
- Establish connectivity between frontend, backend, and database.
- Provide an interactive and responsive airline website.

## 👨‍💻 Project

**Project Name:** Aurelia Air – Airline Reservation & Flight Management System

**Developed by:**  
- Lakshay 

## 📌 Future Enhancements

- Integration with a real payment gateway
- Real-time airline data integration
- Email and SMS booking notifications
- Automated ticket cancellation and refund processing
- Advanced analytics for airline operations
- Enhanced flight tracking and live updates

---

⭐ Aurelia Air aims to provide a modern, efficient, and database-driven airline reservation and flight management experience.
