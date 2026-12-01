# 🎉 College Fest Management System (PHP & MySQL)

A web-based management system built using **Core PHP**, **MySQL**, **HTML5**, **CSS3**, **Bootstrap**, and **JavaScript**. It automates event creation, student registrations, coordinator assignments, venue scheduling, and result tracking for college cultural, technical, and sports fests.

---

## 📋 Table of Contents
- [Project Tasks & Activity Breakdown](#-project-tasks--activity-breakdown)
- [Folder & File Structure](#-folder--file-structure)
- [Database Schema & SQL Code](#-database-schema--sql-code)
- [Installation & Setup (XAMPP/WAMP)](#-installation--setup-xamppwamp)
- [Default Login Credentials](#-default-login-credentials)
- [Contributing](#-contributing)
- [License](#-license)

---

## 📌 Project Tasks & Activity Breakdown

To effectively manage and execute this project from planning to deployment, the workflow is divided into **6 core tasks** with clearly defined **sub-activities**:

### Task 1: Requirement Analysis & System Planning
* **Activity 1.1 – Stakeholder Identification:** Define user roles (`Admin`, `Event Coordinator`, and `Student Participant`) and map their access permissions.
* **Activity 1.2 – Feature Finalization:** List core modules including user authentication, event CRUD, seat capacity validation, attendance marking, and result publishing.
* **Activity 1.3 – Flowchart & Wireframing:** Sketch page layouts for the public landing page, registration forms, and role-based dashboards.

### Task 2: Database Design & Normalization
* **Activity 2.1 – Entity-Relationship (ER) Modeling:** Identify entities (`users`, `events`, `registrations`, `results`) and establish primary/foreign key relationships.
* **Activity 2.2 – Schema Creation:** Write SQL scripts with proper data types, constraints (`UNIQUE`, `ENUM`, `FOREIGN KEY`), and cascading delete rules.
* **Activity 2.3 – Data Seeding:** Insert sample categories, venues, and a default admin account for testing.

### Task 3: Backend Architecture & Authentication Module
* **Activity 3.1 – Database Connection Setup:** Configure a centralized `db.php` file using `mysqli` or `PDO` with error handling.
* **Activity 3.2 – User Registration & Login:** Build secure sign-up and login scripts using PHP `password_hash()` and `password_verify()`.
* **Activity 3.3 – Session & Role Protection:** Implement `$_SESSION` checks on every protected route to prevent unauthorized URL access.

### Task 4: Admin & Coordinator Management Modules
* **Activity 4.1 – Event Management (CRUD):** Create interfaces for Admins to add, edit, delete, and assign coordinators to fest events.
* **Activity 4.2 – Venue & Schedule Conflict Check:** Validate dates, times, and auditorium/room names to prevent double-booking.
* **Activity 4.3 – Participant & Attendance Tracking:** Allow coordinators to view registered students per event, mark attendance, and export lists to CSV.
* **Activity 4.4 – Result & Leaderboard Publishing:** Build forms for coordinators to declare 1st, 2nd, and 3rd place winners.

### Task 5: Student Portal & Registration Workflow
* **Activity 5.1 – Dynamic Event Catalog:** Display active events categorized by Technical, Cultural, Sports, and Workshops with search/filter options.
* **Activity 5.2 – One-Click Event Registration:** Implement server-side checks to prevent duplicate registrations and block sign-ups once `max_participants` is reached.
* **Activity 5.3 – Student Dashboard & Digital Pass:** Show a personalized list of registered events, schedules, and registration status.

### Task 6: Testing, Security Hardening & Deployment
* **Activity 6.1 – Security Auditing:** Apply prepared statements (`mysqli_prepare`) to prevent SQL Injection and `htmlspecialchars()` to prevent XSS attacks.
* **Activity 6.2 – End-to-End Testing:** Test edge cases (full event capacity, invalid logins, unauthorized role access, and mobile responsiveness).
* **Activity 6.3 – GitHub & Server Deployment:** Push clean code with `.gitignore`, upload files to hosting (InfinityFree/000webhost/cPanel), and import the SQL dump.

---

## 📁 Folder & File Structure

```text
college-fest-management/
├── admin/
│   ├── dashboard.php          # Admin overview & statistics cards
│   ├── add_event.php          # Form & logic to create new events
│   ├── edit_event.php         # Update existing event details
│   ├── delete_event.php       # Remove event record
│   ├── manage_users.php       # View students & assign coordinator roles
│   └── view_registrations.php # Master list of all event registrations
├── coordinator/
│   ├── dashboard.php          # Assigned events overview
│   ├── mark_attendance.php    # Check-in registered participants
│   └── publish_results.php    # Upload event winners & scores
├── student/
│   ├── dashboard.php          # Student's registered events & pass info
│   ├── register_event.php     # Backend script to process event booking
│   └── cancel_registration.php# Withdraw from an event
├── config/
│   └── db.php                 # MySQL database connection script
├── includes/
│   ├── header.php             # Reusable HTML head & Bootstrap CSS
│   ├── navbar.php             # Dynamic role-based navigation bar
│   ├── footer.php             # Reusable footer & JS scripts
│   └── auth_check.php         # Session validation middleware
├── assets/
│   ├── css/
│   │   └── style.css          # Custom styling & theme overrides
│   ├── js/
│   │   └── script.js          # Client-side validation & search filters
│   └── images/                # Event banners & fest logos
├── database/
│   └── college_fest.sql       # Complete MySQL database schema & seed data
├── index.php                  # Public landing page & live event showcase
├── login.php                  # User login page & authentication handler
├── register.php               # New student registration page
├── logout.php                 # Destroys session and redirects to home
├── .gitignore                 # Excludes sensitive config/system files
└── README.md                  # Project documentation
```

---

## 🗄️ Database Schema & SQL Code

Save the following SQL code as `database/college_fest.sql` and import it into **phpMyAdmin**:

```sql
-- Create Database
CREATE DATABASE IF NOT EXISTS college_fest;
USE college_fest;

-- 1. Users Table (Admin, Coordinator, Student)
CREATE TABLE users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    phone VARCHAR(15) NOT NULL,
    college_roll_no VARCHAR(50) DEFAULT NULL,
    department VARCHAR(50) DEFAULT NULL,
    password VARCHAR(255) NOT NULL,
    role ENUM('admin', 'coordinator', 'student') DEFAULT 'student',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 2. Events Table
CREATE TABLE events (
    event_id INT AUTO_INCREMENT PRIMARY KEY,
    event_name VARCHAR(150) NOT NULL,
    category ENUM('Technical', 'Cultural', 'Sports', 'Workshop') NOT NULL,
    description TEXT NOT NULL,
    rules TEXT,
    event_date DATE NOT NULL,
    event_time TIME NOT NULL,
    venue VARCHAR(100) NOT NULL,
    max_participants INT NOT NULL DEFAULT 50,
    coordinator_id INT DEFAULT NULL,
    banner_image VARCHAR(255) DEFAULT 'default_event.jpg',
    status ENUM('upcoming', 'ongoing', 'completed') DEFAULT 'upcoming',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (coordinator_id) REFERENCES users(user_id) ON DELETE SET NULL
);

-- 3. Registrations Table
CREATE TABLE registrations (
    reg_id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    event_id INT NOT NULL,
    team_name VARCHAR(100) DEFAULT 'Solo',
    attendance_status ENUM('registered', 'present', 'absent') DEFAULT 'registered',
    registered_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE KEY unique_registration (user_id, event_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (event_id) REFERENCES events(event_id) ON DELETE CASCADE
);

-- 4. Results Table
CREATE TABLE results (
    result_id INT AUTO_INCREMENT PRIMARY KEY,
    event_id INT NOT NULL,
    user_id INT NOT NULL,
    position ENUM('1st Place', '2nd Place', '3rd Place') NOT NULL,
    remarks VARCHAR(255) DEFAULT NULL,
    published_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (event_id) REFERENCES events(event_id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE
);

-- Seed Default Admin User (Password: Admin@123)
INSERT INTO users (full_name, email, phone, password, role) VALUES 
('Fest Administrator', 'admin@collegefest.edu', '9876543210', '$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi', 'admin');

-- Seed Sample Events
INSERT INTO events (event_name, category, description, event_date, event_time, venue, max_participants) VALUES
('CodeSprint Hackathon', 'Technical', '24-hour coding challenge to build innovative web and mobile solutions.', '2026-03-15', '09:00:00', 'Computer Lab Block A', 60),
('Battle of Bands', 'Cultural', 'Live musical showdown featuring college rock and fusion bands.', '2026-03-16', '17:00:00', 'Main Open Air Auditorium', 20);
```

### Sample `config/db.php` Connection File
```php
<?php
$host = "localhost";
$username = "root";
$password = "";
$database = "college_fest";

$conn = mysqli_connect($host, $username, $password, $database);

if (!$conn) {
    die("Database connection failed: " . mysqli_connect_error());
}
?>
```

---

## ⚙️ Installation & Setup (XAMPP/WAMP)

1. **Install Local Server:** Download and install XAMPP or WAMP on your system.
2. **Clone the Repository:**
   ```bash
   git clone https://github.com/your-username/college-fest-management.git
   ```
3. **Move Project Folder:** Copy the `college-fest-management` folder into your server's root directory:
   - **XAMPP:** `C:\xampp\htdocs\`
   - **WAMP:** `C:\wamp64\www\`
4. **Start Services:** Open the XAMPP Control Panel and start **Apache** and **MySQL**.
5. **Import Database:**
   - Open your browser and go to `http://localhost/phpmyadmin`.
   - Click **New**, create a database named `college_fest`, go to the **Import** tab, and upload `database/college_fest.sql`.
6. **Configure Connection:** Open `config/db.php` and verify that `$username` and `$password` match your local MySQL settings.
7. **Run Application:** Visit `http://localhost/college-fest-management/` in your browser.

---

## 🔐 Default Login Credentials

| Role | Email | Password |
| :--- | :--- | :--- |
| **Admin** | `admin@collegefest.edu` | `Admin@123` |

*(Note: New students can sign up directly via `register.php`, and the Admin can promote users to Coordinators via `admin/manage_users.php`.)*

---

## 🤝 Contributing

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/new-module`).
3. Commit your changes (`git commit -m "Add certificate generator"`).
4. Push to the branch (`git push origin feature/new-module`).
5. Open a Pull Request.

---

## 📄 License

This project is open-source and available under the **MIT License**.
