# Library Academy

A comprehensive **Library Management System** built with **Laravel 12** and **Three.js**, combining traditional library administration (cataloging, borrowing, maintenance, and reporting) with an **interactive 3D library map** where visitors and administrators can explore sectors, cupboards, shelves, and books in real time.

---

## Table of Contents

- [Project Overview & Goals](#project-overview--goals)
- [My Role](#my-role)
- [Key Features](#key-features)
- [Screenshots](#screenshots)
- [3D Interactive Library Map](#3d-interactive-library-map)
- [System Architecture](#system-architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [License](#license)

---

## Project Overview & Goals

**Library Academy** is designed to modernize academic and institutional library operations by bridging physical book management with digital accessibility and spatial visualization.

The main goals of the project are:
- **Centralized Cataloging:** Manage book titles, individual physical copies, authors, publishers, sections, and digital PDF files in one place.
- **Spatial Navigation (3D):** Help visitors and staff locate physical books inside the library using an interactive 3D map of sectors, cupboards, and shelves.
- **Streamlined Borrowing & Maintenance:** Track borrowings across different borrower categories (military, civilian, and officers) and monitor book copies undergoing maintenance or binding.
- **Data-Driven Insights:** Provide printable and exportable reports on borrowings and reading trends, alongside full activity and HTTP audit logging.

---

## My Role

As the **Full-Stack Developer** on this project, I was responsible for:
- Designing and implementing the **Laravel 12** backend using the **Repository Pattern** and **Service Layer** for clean, maintainable code.
- Building the **3D Interactive Library Map** using **Three.js** and **OrbitControls**, connecting the 3D scene (sectors, cupboards, shelves, and books) to live backend endpoints.
- Developing the **Admin Dashboard** with role-based access control (RBAC), Yajra DataTables, Excel import/export, and bilingual (Arabic/English) RTL/LTR support.
- Implementing the **Borrowing**, **Maintenance & Binding**, **Digital PDF**, and **Reporting** modules.

---

## Key Features

### 1. Book & Digital Library Management
- **Titles & Physical Copies:** Manage `Book` records and individual `BookCopy` items with unique general numbers, sector/cupboard/shelf placement, and status history (`BookStatusLog`).
- **Digital PDFs:** Upload, preview, download, and delete PDF files linked to book titles (`BookTitleController`).
- **Excel Bulk Import:** Import books in bulk using `BookImportService` and `maatwebsite/excel`.
- **AI PDF Audit & Inspection:** Track and audit AI-inspected PDFs (`AiPdfAuditController`, `AiInspectedBook`).

### 2. Borrowing Management
- Dedicated borrowing workflows for **Military**, **Civilian**, and **Officers** (`BorrowingController`).
- Live search for available book copies and detailed borrower history for students and officers.

### 3. Maintenance & Binding
- Track book copies sent for maintenance or binding (`MaintenanceController`).
- Filter copies by current status, view full status history, and generate printable maintenance reports.

### 4. Reports & Analytics
- **Borrowings Report:** Filterable borrowing statistics with **Excel export** (`BorrowingsReportExport`) and **print-ready views**.
- **Reading & Intellectual Trends:** Analytics on reading trends with **Excel export** (`ReadingTrendsExport`) and printable summaries.

### 5. Administration, Security & Localization
- **Role-Based Access Control (RBAC):** Fine-grained permissions via `Role` and `Admin` models.
- **Audit & Logging:** Activity tracking via `spatie/laravel-activitylog` and request tracking via `HttpLogger`.
- **Bilingual & Theme Support:** Full Arabic/English localization (`mcamara/laravel-localization`) with RTL/LTR layouts and switchable dashboard themes (`royal` and `classic`).

---

## Screenshots

### 3D Interactive Library Map

![3D Interactive Library Map](screenshots/Modern%203D%20Library%20Map%20Experience.png)
*Interactive 3D library map built with Three.js, featuring zone navigation, live book search, and instant shelf highlighting.*

### Admin Dashboard

![Admin Dashboard Overview](screenshots/home_page.jpeg)
*Main admin dashboard displaying real-time library statistics, active borrower distribution, and monthly borrowing/return trends.*

![User Profile](screenshots/profile.png)
*Admin profile management interface for updating personal information, contact details, profile photo, and account password.*

### Library Management

![Book Titles Management](screenshots/book_titles.jpeg)
*Book titles catalog with PDF availability filters, physical copy counts, and digital PDF upload/management.*

![Library Sections](screenshots/sections.png)
*Library sections management with classification ranges, color coding, and active status toggles.*

![Maintenance & Binding](screenshots/maintenance.jpeg)
*Maintenance and binding tracker for monitoring book copies under repair, shelf locations, and full status history.*

### Borrowing and Reports

![Borrowings Management](screenshots/borrowings.jpeg)
*Borrowing management interface with date, status, and course filters alongside detailed borrower records.*

![Reports & Monitoring Center](screenshots/reports.jpeg)
*Centralized reporting hub providing access to borrowing movements, reading trends, and overdue alerts.*

![Print-Ready Borrowing Report](screenshots/print_borrowings.jpeg)
*Print-ready comprehensive borrowing movement report with summary metrics and formatted transaction logs.*

### Other Features

![Students Directory](screenshots/students.jpeg)
*Student directory displaying academic IDs, study levels, enrolled courses, and current borrowing status.*

![Courses & Batches](screenshots/courses.png)
*Courses and academic batches management with search, status toggles, and quick actions.*

---

## 3D Interactive Library Map

One of the standout features of **Library Academy** is the **3D Library Map** (`/3dMap`), built with local **Three.js** and **OrbitControls** (capable of running completely offline).

- **3D Physical Layout:** Renders library **Sectors**, **Cupboards/Cabinets**, **Shelves**, and **Books on shelves** in an interactive 3D environment (`resources/views/test3d/test1.blade.php`).
- **Click-to-Inspect Shelves & Cupboards:** Clicking any shelf or cupboard in the 3D scene fetches the live list of registered book copies and displays them in a side panel (`/3d/shelf-books`).
- **Live 3D Book Search:** Search for books by title, author, or general number (`/3d/search-books`) to highlight their exact sector, cupboard, and shelf and smoothly focus the camera on their location.
- **Direct PDF Access:** Open a book's digital PDF directly from the 3D map interface (`/3d/book-pdf/{id}`).
- **Admin Cupboard Mapping:** Authenticated administrators can assign cupboards to library sections, view section capacity requirements, and save or clear sector mappings (`/3d/save-cupboard-mappings`, `/3d/clear-sector-mappings`).

---

## System Architecture

The application follows a **layered MVC architecture** in Laravel, separating HTTP handling, business logic, and data access:

```mermaid
flowchart TD
    A["Client / Browser (Blade + Tailwind CSS + Three.js)"] --> B["Routes (web.php, dashboard.php, admin.php)"]
    B --> C["Controllers (Admin & Dashboard)"]
    C --> D["Services Layer (BaseService, BookImportService, ActivityLogger)"]
    C --> E["Repository Interfaces (e.g. BookRepositoryInterface)"]
    E --> F["Eloquent Repositories (e.g. BookRepository)"]
    F --> G["Eloquent Models (Book, BookCopy, Borrowing, Sector, etc.)"]
    G --> H["Database (MySQL / SQLite)"]
```

- **Controllers (`app/Http/Controllers`):** Separated into `Admin` (auth, roles, settings, activity logs, AI PDF audit) and `Dashboard` (books, copies, borrowings, maintenance, students, officers, courses, sections, publishers, reports).
- **Repository Pattern (`app/Repository`):** `RepositoryInterface` and `Eloquent\Repository` provide a consistent data-access abstraction, extended by domain-specific repositories (`BookRepository`, `BorrowingRepository`, `StudentRepository`, `OfficerRepository`, etc.).
- **Service Layer (`app/Services`):** Encapsulates reusable business logic such as `BaseService`, `BookImportService`, and `ActivityLogger`.
- **Models (`app/Models`):** 23 Eloquent models representing the library domain, including `Book`, `BookCopy`, `Borrowing`, `Sector`, `SectorCupboardMapping`, `Section`, `Student`, `Officer`, `Course`, `Publisher`, `Person`, and `BookStatusLog`.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | PHP ^8.2, Laravel ^12.0 |
| **3D Visualization** | Three.js (`three.min.js`), OrbitControls (`OrbitControls.js`) |
| **Frontend & Styling** | Blade Templates, Tailwind CSS ^4.0, Vite ^6.2, Axios, SweetAlert2, FontAwesome 6 |
| **Data & Reporting** | Yajra Laravel DataTables ^12.4, Maatwebsite Excel ^3.1 |
| **Auth & Security** | Laravel Sanctum ^4.1, Tymon JWT-Auth ^2.2, Spatie Laravel Activitylog ^4.12 |
| **Localization** | Mcamara Laravel Localization ^2.3, Stichoza Google Translate PHP ^5.3 |

---

## Project Structure

```text
library_academy/
├── app/
│   ├── Exports/            # Excel export classes (BorrowingsReportExport, ReadingTrendsExport)
│   ├── Http/Controllers/   # Admin & Dashboard controllers
│   ├── Models/             # Eloquent models (Book, BookCopy, Borrowing, Sector, etc.)
│   ├── Repository/         # Repository interfaces & Eloquent implementations
│   ├── Services/           # Business logic services (BaseService, BookImportService, etc.)
│   └── Traits/             # Reusable traits (e.g., PhotoTrait)
├── database/
│   └── migrations/         # Database schema migrations
├── public/
│   └── assets/             # Offline-ready JS/CSS/Fonts (Three.js, OrbitControls, FontAwesome)
├── resources/
│   └── views/              # Blade views (admin/, dashboard/, test3d/)
└── routes/
    ├── web.php             # Entry route loader
    ├── dashboard.php       # 3D map & dashboard resource routes
    └── admin.php           # Admin auth, settings, logs, and AI PDF audit routes
```

---

## Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd library_academy
   ```

2. **Install PHP & Node dependencies**
   ```bash
   composer install
   npm install
   ```

3. **Configure environment**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
   Update `.env` with your database credentials.

4. **Run database migrations**
   ```bash
   php artisan migrate
   ```

5. **Build frontend assets & start the server**
   ```bash
   npm run build
   php artisan serve
   ```
   Or run the combined development script:
   ```bash
   composer run dev
   ```

