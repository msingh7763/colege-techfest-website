# colege-techfest-website
# 🎓 College TechFest Website

A full-stack web application developed to manage our college TechFest. The website allows students to explore technical events, register for competitions, view schedules, and receive fest updates. Admins can manage events, participants, and registrations through a dedicated dashboard.

**Technology:** PHP, MySQL, HTML, CSS, JavaScript, Bootstrap

**Project Status:** Planning and Development

---

## 1. Project Objectives

- Develop a responsive college TechFest website.
- Display all technical and non-technical events.
- Allow students to register for events.
- Provide event schedules and venue information.
- Implement student login and registration.
- Create an admin dashboard.
- Manage participants and event registrations.
- Store all information securely in MySQL.

## 2. Technology Stack

| Technology | Usage |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling |
| Bootstrap 5 | Responsive UI |
| JavaScript | Interactive functionality |
| PHP 8+ | Server-side development |
| MySQL 8+ | Database |
| Apache | Local web server |
| XAMPP | Local development environment |
| phpMyAdmin | Database management |
| GitHub | Version control |

## 3. Project Duration

**Estimated duration: 20 working days (4 weeks)**

| Phase | Tasks | Duration |
|---|---|---|
| Phase 1 | Planning and UI/UX Design | 2 Days |
| Phase 2 | Project Setup and Database | 2 Days |
| Phase 3 | Frontend Development | 5 Days |
| Phase 4 | PHP Backend Development | 4 Days |
| Phase 5 | Authentication and Registration | 2 Days |
| Phase 6 | Admin Dashboard | 2 Days |
| Phase 7 | Testing and Deployment | 3 Days |
| **Total** | | **20 Days** |

## 4. Detailed Development Tasks

### Phase 1: Planning and UI/UX Design (Day 1–2)

- [ ] Finalize project requirements.
- [ ] Identify user roles (Student and Admin).
- [ ] Finalize website modules.
- [ ] Create homepage wireframe.
- [ ] Decide colors, typography, and layout.
- [ ] Design navigation bar and footer.
- [ ] Plan mobile and desktop responsiveness.

**Deliverable:** Finalized website design and project requirements.

### Phase 2: Project Setup and Database (Day 3–4)

- [ ] Install XAMPP.
- [ ] Start Apache and MySQL.
- [ ] Create project folder inside `htdocs`.
- [ ] Create the project directory structure.
- [ ] Create MySQL database.
- [ ] Create database tables.
- [ ] Configure PHP database connection.
- [ ] Test PHP and MySQL connectivity.

**Deliverable:** Working PHP environment and database.

### Phase 3: Frontend Development (Day 5–9)

**Task 3.1: Homepage**
- [ ] Create homepage.
- [ ] Add TechFest logo and title.
- [ ] Create hero section.
- [ ] Add countdown timer.
- [ ] Display featured events.
- [ ] Add registration buttons.

**Task 3.2: Navigation**
- [ ] Create responsive navigation bar.
- [ ] Add Home, About, Events, Schedule, and Contact.
- [ ] Add Login and Register buttons.
- [ ] Implement mobile menu.

**Task 3.3: Events Page**
- [ ] Create event cards.
- [ ] Display event descriptions.
- [ ] Display event dates and venues.
- [ ] Add event categories.
- [ ] Add event details page.

**Task 3.4: Other Pages**
- [ ] About Us page.
- [ ] Event Schedule page.
- [ ] Sponsors page.
- [ ] Gallery page.
- [ ] Contact page.

**Deliverable:** Complete responsive frontend.

### Phase 4: PHP Backend Development (Day 10–13)

- [ ] Create database connection using PDO.
- [ ] Create reusable PHP configuration files.
- [ ] Implement event fetching functionality.
- [ ] Fetch events dynamically from MySQL.
- [ ] Create event details functionality.
- [ ] Implement contact form submission.
- [ ] Add server-side validation.
- [ ] Handle database errors.

**Deliverable:** Dynamic website connected with MySQL.

### Phase 5: Authentication and Registration (Day 14–15)

- [ ] Create student signup page.
- [ ] Create student login page.
- [ ] Implement PHP sessions.
- [ ] Secure passwords using `password_hash()`.
- [ ] Verify passwords using `password_verify()`.
- [ ] Create logout functionality.
- [ ] Implement event registration.
- [ ] Prevent duplicate registrations.
- [ ] Display registration confirmation.
- [ ] Display registered events in student dashboard.

**Deliverable:** Working student authentication and event registration.

### Phase 6: Admin Dashboard (Day 16–17)

- [ ] Create admin login.
- [ ] Implement role-based access.
- [ ] Create admin dashboard.
- [ ] Add new events.
- [ ] Update existing events.
- [ ] Delete events.
- [ ] View registered participants.
- [ ] Search and filter registrations.
- [ ] View event-wise registration statistics.

**Deliverable:** Functional admin dashboard.

### Phase 7: Testing and Deployment (Day 18–20)

- [ ] Test all website pages.
- [ ] Test registration functionality.
- [ ] Test login and logout.
- [ ] Test database operations.
- [ ] Test admin permissions.
- [ ] Check mobile responsiveness.
- [ ] Fix bugs and errors.
- [ ] Prepare production configuration.
- [ ] Deploy PHP website and MySQL database.
- [ ] Update project documentation.

**Deliverable:** Tested and deployed TechFest website.

---

# 5. Project File Structure

The project will follow a modular PHP structure.

```text
college-techfest-website/
│
├── index.php
│
├── config/
│   └── database.php
│
├── includes/
│   ├── header.php
│   ├── navbar.php
│   ├── footer.php
│   └── auth_check.php
│
├── assets/
│   ├── css/
│   │   ├── style.css
│   │   └── responsive.css
│   │
│   ├── js/
│   │   └── script.js
│   │
│   └── images/
│       ├── logo.png
│       ├── banner.jpg
│       └── events/
│
├── pages/
│   ├── about.php
│   ├── events.php
│   ├── event-details.php
│   ├── schedule.php
│   ├── sponsors.php
│   ├── gallery.php
│   └── contact.php
│
├── auth/
│   ├── login.php
│   ├── register.php
│   └── logout.php
│
├── student/
│   ├── dashboard.php
│   ├── my-registrations.php
│   └── register-event.php
│
├── admin/
│   ├── dashboard.php
│   ├── events.php
│   ├── add-event.php
│   ├── edit-event.php
│   ├── delete-event.php
│   ├── registrations.php
│   └── participants.php
│
├── actions/
│   ├── contact-submit.php
│   └── event-register.php
│
├── database/
│   └── techfest.sql
│
└── README.md
```

### Folder Explanation

| Folder/File | Responsibility |
|---|---|
| config/ | Database configuration |
| includes/ | Reusable PHP components |
| assets/ | CSS, JavaScript and images |
| pages/ | Public website pages |
| auth/ | Login, signup and logout |
| student/ | Student dashboard |
| admin/ | Admin dashboard and management |
| actions/ | Form processing |
| database/ | MySQL database script |

---

# 6. Database Design (MySQL)

**Database Name:** `techfest_db`

The application will initially use five main tables.

| Table | Purpose |
|---|---|
| users | Stores student and admin accounts |
| events | Stores event information |
| registrations | Stores participant registrations |
| sponsors | Stores sponsor information |
| contact_messages | Stores contact form submissions |

## Task 6.1: Create Database

Open phpMyAdmin and execute:

```sql
CREATE DATABASE techfest_db;

USE techfest_db;
```

## Task 6.2: Create Users Table

Stores student and admin information.

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    phone VARCHAR(15),
    role ENUM('student', 'admin') DEFAULT 'student',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Task 6.3: Create Events Table

Stores all TechFest events.

```sql
CREATE TABLE events (
    id INT AUTO_INCREMENT PRIMARY KEY,
    event_name VARCHAR(150) NOT NULL,
    description TEXT,
    category VARCHAR(100),
    event_date DATE NOT NULL,
    event_time TIME,
    venue VARCHAR(150),
    registration_deadline DATE,
    max_participants INT,
    image VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Task 6.4: Create Registrations Table

Connects students with events.

```sql
CREATE TABLE registrations (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    event_id INT NOT NULL,
    registration_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status ENUM('registered', 'cancelled')
        DEFAULT 'registered',

    UNIQUE KEY unique_registration (user_id, event_id),

    FOREIGN KEY (user_id)
        REFERENCES users(id)
        ON DELETE CASCADE,

    FOREIGN KEY (event_id)
        REFERENCES events(id)
        ON DELETE CASCADE
);
```

## Task 6.5: Create Sponsors Table

```sql
CREATE TABLE sponsors (
    id INT AUTO_INCREMENT PRIMARY KEY,
    sponsor_name VARCHAR(150) NOT NULL,
    logo VARCHAR(255),
    website VARCHAR(255),
    sponsor_category VARCHAR(100)
);
```

## Task 6.6: Create Contact Messages Table

```sql
CREATE TABLE contact_messages (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL,
    subject VARCHAR(200),
    message TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Task 6.7: Insert Sample Events

```sql
INSERT INTO events
(event_name, description, category,
 event_date, event_time, venue)
VALUES
('Code Clash', 'Competitive coding challenge',
 'Coding', '2027-02-10', '10:00:00',
 'Computer Lab'),

('Robo Race', 'Robotics racing competition',
 'Robotics', '2027-02-10', '12:00:00',
 'Main Ground'),

('Web Innovation', 'Website development competition',
 'Development', '2027-02-11', '11:00:00',
 'Seminar Hall');
```

*Note: These are sample event records. Replace dates and venues with the actual TechFest schedule.*

---

# 7. PHP Database Connection

File: `config/database.php`

Use PDO to establish a secure connection between PHP and MySQL.

```php
<?php

$host = "localhost";
$dbname = "techfest_db";
$username = "root";
$password = "";

try {

    $pdo = new PDO(
        "mysql:host=$host;dbname=$dbname;charset=utf8mb4",
        $username,
        $password
    );

    $pdo->setAttribute(
        PDO::ATTR_ERRMODE,
        PDO::ERRMODE_EXCEPTION
    );

} catch (PDOException $e) {

    error_log($e->getMessage());

    die("Database connection failed.");

}
?>
```

For local XAMPP development, the default MySQL username is commonly `root` with an empty password. Configure credentials appropriately for production.

## 8. Example: Fetch Events Using PHP

File: `pages/events.php`

```php
<?php

require_once '../config/database.php';

$sql = "SELECT * FROM events ORDER BY event_date ASC";

$stmt = $pdo->prepare($sql);
$stmt->execute();

$events = $stmt->fetchAll(PDO::FETCH_ASSOC);

?>

<h1>Upcoming TechFest Events</h1>

<?php foreach ($events as $event): ?>

    <div class="event-card">

        <h2>
            <?= htmlspecialchars($event['event_name']) ?>
        </h2>

        <p>
            <?= htmlspecialchars($event['description'] ?? '') ?>
        </p>

        <p>
            Date:
            <?= htmlspecialchars($event['event_date']) ?>
        </p>

        <p>
            Venue:
            <?= htmlspecialchars($event['venue'] ?? '') ?>
        </p>

    </div>

<?php endforeach; ?>
```

This page dynamically retrieves events from the MySQL database instead of displaying hardcoded event information.

---

# 9. GitHub Collaboration Workflow

### Branch Structure

```text
main
  |
  └── develop
        |
        ├── feature/homepage
        ├── feature/events
        ├── feature/authentication
        ├── feature/database
        ├── feature/student-dashboard
        └── feature/admin-dashboard
```

### Git Commands

```bash
# Clone repository
git clone YOUR_REPOSITORY_URL

# Create development branch
git checkout -b develop

# Create a feature branch
git checkout -b feature/homepage

# Add changes
git add .

# Commit changes
git commit -m "feat: create homepage"

# Push changes
git push origin feature/homepage
```

Create a Pull Request to merge completed work into `develop`.

---

# 10. Task Distribution

Suggested distribution for four team members:

| Member | Assigned Tasks |
|---|---|
| Member 1 | Homepage, About, Navigation |
| Member 2 | Events, Schedule, Gallery |
| Member 3 | PHP, MySQL, Database, Authentication |
| Member 4 | Student Dashboard, Admin Dashboard, Integration |

All members participate in testing, code reviews, and deployment.

---

# 11. Security Requirements

- Use `password_hash()` and `password_verify()` for passwords.
- Use PDO prepared statements for database queries.
- Validate all user inputs on the server.
- Use PHP sessions for authentication.
- Implement role-based access control.
- Protect forms against CSRF attacks.
- Escape output using `htmlspecialchars()`.
- Never expose database credentials in GitHub.
- Validate uploaded files and restrict file types.
- Prevent unauthorized access to admin pages.

---

# 12. Final Project Checklist

- [ ] Project setup completed.
- [ ] Database created.
- [ ] PHP and MySQL connected.
- [ ] Homepage completed.
- [ ] Events module completed.
- [ ] Schedule module completed.
- [ ] Student signup and login completed.
- [ ] Event registration completed.
- [ ] Student dashboard completed.
- [ ] Admin dashboard completed.
- [ ] Contact form completed.
- [ ] Website tested.
- [ ] Responsive design completed.
- [ ] Website deployed.
- [ ] README documentation updated.

## 13. Future Enhancements

- QR-code-based entry passes.
- Automatic email confirmations.
- Digital participation certificates.
- Live event leaderboards.
- Attendance management.
- Payment integration.
- Real-time event announcements.

---

**Project:** College TechFest Website

**Backend:** PHP

**Database:** MySQL

**Frontend:** HTML, CSS, Bootstrap, JavaScript

**Estimated Duration:** 20 Working Days

**Development Goal:** Build a centralized platform for managing college TechFest events, student registrations, schedules, and administration.
