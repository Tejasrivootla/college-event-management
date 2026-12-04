# College Event Management System

A complete website for publishing campus events and letting students register for them.
Built with **Spring Boot 4.0.1**, **Spring Security**, **Spring Data JPA**, **Thymeleaf** and **MySQL**.

## Features

**Visitors**
- Home page with the next event shown as a ticket with a live countdown, browse by category, and upcoming events
- Events page with search (title, venue, club), category filter, upcoming / past / all, and pagination
- Event detail page with date, time, venue, organiser, live seat count, registration deadline and related events
- About and Contact pages (contact form messages go to the admin panel)

**Students**
- Sign up and sign in (passwords stored with BCrypt, "keep me signed in" option)
- Register for an event in one click, with checks for full events, closed deadlines, past events and duplicates
- My events dashboard: upcoming registrations, past events with attendance, cancel a registration
- Printable entry pass with a unique pass number (for example `EV3-1004`)
- Profile page: update name, department, year, phone and password

**Admin**
- Overview: upcoming events, seats booked, open seats, student count, events filling fastest, latest registrations
- Create, edit and delete events (with validation: end time after start, deadline before event, capacity not below current registrations)
- Attendee list per event with live filter, mark students present, **download as CSV** (opens in Excel)
- Student list and contact messages (mark done / reopen)

**General**
- Responsive design (phone, tablet, desktop), keyboard-friendly, print styles for passes
- Friendly 404 / 403 / 500 error page
- Sample events and accounts are created on first start

## Demo accounts

| Role    | Email                 | Password     |
|---------|-----------------------|--------------|
| Admin   | admin@college.edu     | admin123     |
| Student | student@college.edu   | student123   |

Change the admin password in `application.properties` (`app.admin.password`) before using it for real.

## How to run

You need **Java 17 or newer**.

### Option A: with MySQL (default)

1. Start MySQL.
2. Open `src/main/resources/application.properties` and set your MySQL username and password:
   ```properties
   spring.datasource.username=root
   spring.datasource.password=root
   ```
   The `college_events` database is created automatically.
3. Run:
   ```bash
   # Windows
   mvnw.cmd spring-boot:run
   # Mac / Linux
   ./mvnw spring-boot:run
   ```
4. Open http://localhost:8080

### Option B: quick demo without MySQL (H2 database)

```bash
mvnw.cmd spring-boot:run -Dspring-boot.run.profiles=h2
```
Data is saved in the `data/` folder.

### From Eclipse / IntelliJ / STS

Import as an existing Maven project and run `CollegeEventManagementApplication`.
For the H2 demo, add `--spring.profiles.active=h2` to the program arguments.

## Project structure

```
src/main/java/com/college/eventmanagement
├── CollegeEventManagementApplication.java   app entry point
├── config/DataSeeder.java                   admin account + sample data on first start
├── dto/                                     SignupForm, ProfileForm
├── model/                                   Event, User, Registration, ContactMessage, enums
├── repository/                              Spring Data JPA repositories
├── security/                                SecurityConfig, AppUserDetailsService
├── service/                                 EventService, RegistrationService, UserService
└── web/                                     Home, Event, Auth, Dashboard, Admin controllers

src/main/resources
├── application.properties                  MySQL settings (default)
├── application-h2.properties               H2 demo settings
├── static/css/style.css                    all styling
├── static/js/app.js                        menu, countdown, filters, confirmations
└── templates/                              Thymeleaf pages (admin/ for the admin panel)
```

## Main URLs

| URL | Who | What |
|-----|-----|------|
| `/` | everyone | Home |
| `/events` | everyone | Browse and search events |
| `/events/{id}` | everyone | Event details and registration |
| `/signup`, `/login` | everyone | Create account, sign in |
| `/dashboard` | students | My registrations and passes |
| `/profile` | signed in | Edit profile and password |
| `/admin` | admin | Admin overview |
| `/admin/events` | admin | Manage events |
| `/admin/students`, `/admin/messages` | admin | Students, contact messages |

## Database tables

`users`, `events`, `registrations` (one row per student per event, unique on user + event),
`contact_messages`. Tables are created automatically by Hibernate (`ddl-auto=update`).
