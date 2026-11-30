# Harmony Music School

A role-based music school management website built with **HTML, CSS and JavaScript** for our Internet Programming course. It replaces spreadsheets, paper records and scattered messages with one central application for users, courses, lesson bookings and reports.

## Problem Statement

Music schools that rely on spreadsheets, paper records or disconnected communication end up with duplicate data, missed updates and inefficient operations. This project centralizes core records, user interactions, workflows and status reporting in a single web application.

## Features

- **Registration and login** with form validation (name, email format, password length, duplicate email check)
- **Role-based access** for three roles: Admin, Teacher and Student. Each role sees only its own pages
- **Dashboard** with summary cards and the latest notifications
- **CRUD operations** (create, read, update, delete) for users and courses
- **Search and filter** on users (by text and role), courses (by title and instrument) and bookings (by status)
- **Booking workflow:** a student requests a lesson, the request starts as *Pending*, and a teacher or admin approves or rejects it. The student can cancel while it is pending
- **Status tracking** with colour-coded statuses: Pending, Approved, Rejected, Cancelled
- **Notifications and confirmations** after every action
- **Basic reports:** bookings by status, bookings per course and income from approved lessons, with a print button
- **Responsive UI** that works on desktop and mobile screens

## Roles and Permissions

| Feature | Admin | Teacher | Student |
|---|---|---|---|
| Dashboard | Yes | Yes | Yes |
| Manage users | Yes | No | No |
| Manage courses (add, edit, delete) | Yes | No | No |
| View and search courses | Yes | Yes | Yes |
| Request a lesson | No | No | Yes |
| Approve or reject bookings | Yes | Yes (own courses) | No |
| Cancel own pending booking | No | No | Yes |
| Delete bookings | Yes | No | No |
| Reports | Yes | No | No |

## Demo Accounts

| Role | Email | Password |
|---|---|---|
| Admin | admin@music.com | admin123 |
| Teacher | teacher@music.com | teacher123 |
| Student | student@music.com | student123 |

If the demo logins are rejected (for example because of old saved data in the browser), click **Reset demo data** on the login page.

## Technologies Used

- **HTML5** for the page structure and forms
- **CSS3** for styling, Flexbox layout and a media query for responsiveness
- **JavaScript (vanilla)** for all the logic: login, validation, role checks, CRUD, search, booking workflow and reports
- **localStorage** (browser storage) to keep data after a page refresh

No frameworks, libraries or server are required.

## How to Run

1. Download or clone this repository:
   ```
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
2. Open `music-school.html` in a web browser (Chrome, Edge or Firefox). Double-clicking the file is enough.
3. Log in with one of the demo accounts above, or register a new student or teacher account.

## Project Structure

```
.
├── music-school.html   # The whole application: HTML, CSS and JavaScript in one file
└── README.md
```

## How It Works

- **Data storage:** all data (users, courses, bookings, notifications) is kept in one JavaScript object called `db`. It is saved to `localStorage` as JSON text and loaded again on every visit. If the browser blocks `localStorage`, the app falls back to memory so it still works (but the data is lost on refresh).
- **Pages:** the HTML has one empty content area. JavaScript functions such as `dashboardPage()`, `usersPage()`, `coursesPage()`, `bookingsPage()` and `reportsPage()` build each page and place it there.
- **Role-based access:** a `menus` object lists the pages each role may open. The navigation is built from it, and `show()` checks it again before drawing a page.
- **Booking status flow:** `Pending` → `Approved` or `Rejected` (by teacher or admin), or `Pending` → `Cancelled` (by the student).

## Validation Rules

- Names need at least 2 characters, and course titles at least 3
- Emails must look valid and must be unique
- Passwords need at least 6 characters
- Course prices must be greater than 0
- Booking dates cannot be in the past, and a student cannot book the same course on the same date twice
- A course that has bookings cannot be deleted, and an admin cannot delete or change the role of their own account

## Known Limitations

This is a learning project, so some things are simplified:

- Passwords are stored as plain text. A real application must hash them
- Data lives only in the user's browser, so there is no shared database or real server
- Notifications appear inside the app. No emails or SMS messages are sent
- User input is not escaped before it is displayed

## Future Improvements

- Backend server and a real database
- Secure authentication with hashed passwords
- Email notifications
- Teacher availability and a calendar view
- Payment tracking and attendance records

## Team

| Name | Contribution |
|---|---|
| Pulkit | Page structure, registration and login, role-based access |
| Milind | User and course management, search and filters |
| Aayush | Booking workflow, notifications, reports, responsive design |

*Internet Programming course project.*
