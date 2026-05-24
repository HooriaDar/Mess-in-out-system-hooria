# Mess In/Out Management System (DBMS Project)

A web-based meal attendance system for hostels, universities, and cafeteria mess facilities. It supports student IN/OUT marking, admin monitoring, worker management, feedback, reporting, billing, and role-based access control.
This project was initially built as a team for DBMS project at GIKI.

## Technology

Frontend: HTML, CSS, JavaScript
Backend: Node.js, Express
Database: PostgreSQL
API Style: REST

## Project Structure

```text
data.sql
package.json
src/
  db.js
  server.js
  middleware/
    auth.js
  routes/
    attendance.js
    auth.js
    bills.js
    feedback.js
    meals.js
    reports.js
    students.js
    workers.js
public/
  index.html
  styles.css
  app.js
```

## Database Setup

Create the PostgreSQL database:

```bash
createdb mess_in_out_system
psql -d mess_in_out_system -f data.sql
```

If you use pgAdmin, create a database named `mess_in_out_system`, open the query tool, and run the contents of `data.sql`.

## App Setup

Install dependencies:

```bash
npm install
```

Create an environment file:

```bash
copy .env.example .env
```

Update `.env` with your PostgreSQL password:

```text
PORT=3000
DATABASE_URL=postgres://postgres:your_password@localhost:5433/mess_in_out_system
JWT_SECRET=change-this-secret
```

Start the server:

```bash
npm start
```

Open:

```text
http://localhost:3000
```

## Demo Logins

| Role | Email | Password |
| --- | --- | --- |
| Admin | admin@mess.edu | admin123 |
| Student | ali.khan@student.edu | student123 |
| Worker | bilal.worker@mess.edu | worker123 |

## Main Features

- Student registration and authentication
- Meal IN/OUT attendance marking
- Admin dashboard with operational counts
- Worker/staff management
- Student feedback system
- Automated attendance records
- PostgreSQL-driven record management
- Daily and monthly reports
- Role-based access control
- Billing and payment records
- Admin/worker attendance marking for any student
- Admin bill generation from marked IN meals
- Admin feedback review/resolution
- Admin student and worker removal

## Screenshots

### Login Page
![Login Page](screenshots/loginpage.png)
### Student Dashboard
![Student Dashboard](<Screenshot 2026-05-06 012126.png>)
### Admin Dashboard
![Admin Dashboard](<Screenshot 2026-05-06 012145.png>)
![Attendance record](<Screenshot 2026-05-06 012324.png>)
## Worker Dashboard
![Worker Dashboard](<Screenshot 2026-05-06 012404.png>)

## Security Note

This project uses demo credentials and plain text passwords for educational purposes only. In production, passwords should be hashed using bcrypt and environment variables must never be exposed.

