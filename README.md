# ClinicBrightSmile

A comprehensive dental clinic management system built with PHP and MySQL. This web application provides both client-facing services and an administrative dashboard for managing dental appointments, treatments, payments, and patient information.

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Technology Stack](#technology-stack)
- [Installation](#installation)
- [Usage](#usage)
- [Project Status](#project-status)

## 🏥 Project Overview

ClinicBrightSmile is a university project designed to streamline dental clinic operations. The system caters to both patients (client frontend) and clinic staff (admin panel), providing a complete solution for appointment booking, treatment management, and payment tracking.

## ✨ Features

### Client-Side Features
- **Service Browsing**: Explore dental services including:
  - Teeth Whitening (Blanchiments)
  - Tooth Extraction (Extraction dentaire)
  - Dental Prosthetics (Prothèses)
  - Other Dental Care (Soins)
- **User Authentication**: Secure patient sign-up and login
- **Appointment Booking**: Schedule dental appointments with ease
- **Profile Management**: Update personal information and password
- **Appointment Tracking**: View and manage scheduled appointments

### Admin Dashboard Features
- **Dashboard Overview**: View comprehensive statistics and metrics
  - Total number of treatments
  - Treatments breakdown by type
  - Appointment management
- **Patient Management**: Manage patient records and information
- **Treatment Management**: Track and manage different types of dental treatments
- **Appointment Management**: Schedule, update, and track appointments
- **Payment Processing**: Handle payment records and invoices
- **Product Inventory**: Manage dental products and supplies
- **Statistics & Reports**: View clinic analytics and performance metrics
- **User Management**: Manage admin accounts and members

## 📁 Project Structure

```
clinicBrightSmile/
├── admin/                          # Admin dashboard & management panel
│   ├── dashboard.php              # Main admin dashboard
│   ├── manage.php                 # Treatment management
│   ├── rendezvous.php             # Appointment management
│   ├── paiment.php                # Payment processing
│   ├── product.php                # Product/inventory management
│   ├── soins.php                  # Treatment records
│   ├── statictique.php            # Statistics and reports
│   ├── membres.php                # Staff management
│   ├── index.php                  # Admin login page
│   ├── connect.php                # Database configuration
│   ├── init.php                   # Admin initialization
│   ├── insert.php, update.php     # CRUD operations
│   ├── includes/                  # Admin-specific includes
│   │   ├── function/
│   │   │   └── function.php       # Helper functions
│   │   └── templates/
│   │       ├── header.php         # Admin header
│   │       ├── navbar.php         # Admin navigation
│   │       └── footer.php         # Admin footer
│   └── layout/                    # Admin UI assets
│       ├── css/                   # Stylesheets (Bootstrap, custom styles)
│       ├── js/                    # JavaScript files (Bootstrap, jQuery)
│       └── imgs/                  # Images and icons
│
├── layout/                        # Client-facing frontend
│   ├── index.php                  # Home/landing page
│   ├── signin.php                 # Login page
│   ├── connecter.php              # Patient sign-up
│   ├── client.php                 # Patient dashboard
│   ├── rendezvous.php             # Appointment booking
│   ├── soins.php                  # Service details
│   ├── blanchiment.php            # Teeth whitening page
│   ├── extraction.php             # Tooth extraction page
│   ├── prothese.php               # Prosthetics page
│   ├── medecin.php                # Doctor profiles
│   ├── edit.php                   # Profile management
│   ├── motpasse.php               # Password management
│   ├── update_appointment.php      # Appointment updates
│   ├── connect.php                # Database configuration
│   ├── css/                       # Stylesheets (Bootstrap, custom designs)
│   ├── js/                        # JavaScript utilities (jQuery, Bootstrap)
│   └── imgs/                      # Images and visual assets
│
├── include/                       # Shared utilities
│   ├── function/
│   │   └── funtion.php           # Shared helper functions
│   └── templates/
│       ├── header.php            # Shared header template
│       └── footer.php            # Shared footer template
│
└── README.md                      # Project documentation
```

## 🛠️ Technology Stack

- **Backend**: PHP 7.x+
- **Database**: MySQL with PDO
- **Frontend**: HTML5, CSS3, Bootstrap 5
- **JavaScript**: jQuery, Bootstrap Bundle
- **Icons & Fonts**: Font Awesome
- **Server**: Apache (XAMPP/Local Development)

## ⚙️ Installation

### Prerequisites
- PHP 7.0 or higher
- MySQL Server
- Apache Web Server (XAMPP recommended)
- Modern web browser

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/Rassim-coder/ClinicBrightSmile.git
   cd clinicBrightSmile
   ```

2. **Configure database connection**
   - Update database credentials in `admin/connect.php` and `layout/connect.php`
   ```php
   $dns = 'mysql:host=localhost;dbname=clinic';
   $user = 'root';
   $pass = '';
   ```

3. **Create database**
   - Create a MySQL database named `clinic`
   - Import the database schema (if provided)

4. **Place in web root**
   - Copy the project folder to your Apache `htdocs` directory
   - For XAMPP: `C:/xampp/htdocs/clinicBrightSmile`

5. **Access the application**
   - **Client**: `http://localhost/clinicBrightSmile/layout/`
   - **Admin**: `http://localhost/clinicBrightSmile/admin/`

## 📖 Usage

### For Patients
1. Navigate to the home page
2. Create an account or sign in
3. Browse available dental services
4. Book an appointment
5. Manage your profile and appointments

### For Admin
1. Login with admin credentials at `/admin/index.php`
2. Access the dashboard to view statistics
3. Manage patients, appointments, treatments, and payments
4. Generate reports and track clinic performance

## 📝 Project Status

**University Project** - This is an educational project demonstrating full-stack web development with PHP and MySQL, including user authentication, CRUD operations, and responsive UI design.

---


