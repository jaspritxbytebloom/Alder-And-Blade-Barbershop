# Alder & Blade — Barbershop & Salon Booking Platform

<p align="center">
  <strong>Traditional Craft. Modern Precision.</strong><br>
  A premium barbershop and salon booking experience with an appointment-management dashboard.
</p>

<p align="center">
  <a href="https://github.com/jaspritxbytebloom/Alder-And-Blade-Barbershop"><img src="https://img.shields.io/badge/Project-GitHub-181717?logo=github" alt="GitHub"></a>
  <img src="https://img.shields.io/badge/PHP-8.x-777BB4?logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/JavaScript-Frontend-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Responsive-Design-success" alt="Responsive design">
</p>

---

## Overview

**Alder & Blade** is a barbershop and salon booking and management web application. It pairs a dark, editorial-style public website with a practical administrative interface for managing appointment requests and salon operations.

Customers can explore services, request an individual appointment or coordinate a group booking. The admin area provides a central place to review and manage appointments and business settings.

## Highlights

### Public website
- Premium dark visual theme with warm gold accents.
- Responsive page layout and navigation.
- Service catalogue with prices and estimated durations.
- Brand and craft presentation.
- Booking entry points from the website.

### Appointment booking
- Individual appointment requests.
- Group booking requests for up to **8 people**.
- Multiple services per guest.
- Customer contact details.
- Dynamic booking summary with estimated price and duration.
- Booking reference generation.
- Request acknowledgement.

### Admin management
- Dashboard overview of booking activity.
- Pending, confirmed and other appointment status views.
- Upcoming appointment list.
- Appointment details and filtering.
- Appointment confirmation and status management.
- Appointment rescheduling, cancellation and completion.
- Service catalogue management.
- Business-hours management.
- Blocked dates.
- Booking and shop settings.
- Account and security settings.

### Email notifications
Email notifications cover important appointment lifecycle events:

- Appointment request received
- Appointment confirmed
- Appointment cancelled
- Appointment rescheduled
- Appointment completed

See the email workflow gallery below.

---

## Screenshots

### Public website

| Homepage | Services |
|---|---|
| ![Homepage](01.png) | ![Services](02.png) |

### Craft & booking experience

| Craft section | Booking options |
|---|---|
| ![Craft](03.png) | ![Booking options](04.png) |

### Booking flow

| Booking form | Booking confirmation |
|---|---|
| ![Booking form](05.png) | ![Booking confirmation](06.png) |

### Admin dashboard

| Dashboard | Appointments |
|---|---|
| ![Admin dashboard](07.png) | ![Appointments](08.png) |

### Email notification workflow

![Alder & Blade email notifications](alder_blade_email_notifications_collage.png)

---

## Technology stack

- **Backend:** PHP
- **Database:** MySQL
- **Database interface:** MySQLi
- **Frontend:** HTML5, CSS3, JavaScript
- **UI:** Bootstrap (repository topic/implementation)
- **Approach:** Server-rendered web application

> This list reflects the project documentation and repository metadata. Please verify exact framework/library versions against the source before deploying.

---

## Installation

> Installation details may vary depending on the database schema and configuration files included in the current repository.

1. Clone the repository:

   ```bash
   git clone https://github.com/jaspritxbytebloom/Alder-And-Blade-Barbershop.git
   ```

2. Place the project in your local PHP web-server directory (for example, `htdocs` in XAMPP).

3. Create the MySQL database required by the project.

4. Import the project's database SQL file, if included.

5. Update the database connection configuration with your local database credentials.

6. Start Apache and MySQL from your local server environment.

7. Open the project in your browser using your local server URL.

**Before installation:** inspect the project files for the exact database name, SQL import file, configuration location, and entry point. These are not specified here to avoid inventing project-specific details.

---

## Security and deployment notes

Before deploying publicly, review and test:

- Prepared statements for database queries.
- Server-side validation for all submitted data.
- Output escaping to prevent XSS.
- CSRF protection for state-changing actions.
- Authentication, session handling and access control.
- Secure handling of credentials and configuration.
- Appointment data integrity and race conditions.
- Email delivery configuration and error handling.
- Production error logging and disabled debug output.
- HTTPS and secure cookie settings.

Do not use real customer data in screenshots, demos or public repositories. Review screenshots and repository files for sensitive information before publishing.

---

## Project status

Alder & Blade is a portfolio and development project. Features, deployment instructions and security controls should be verified against the current code before production use.

## License

No license has been specified yet. Until a license is added, reuse, redistribution and modification permissions are not explicitly granted.

---

<p align="center">
  <strong>Alder & Blade</strong><br>
  Craft. Detail. Ritual.
</p>
