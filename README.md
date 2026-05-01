# Mazouzi - Job Portal Platform

Mazouzi is a comprehensive job board application built with a modern tech stack, designed to connect job seekers with recruiters efficiently.

## 🏗 Project Structure

The project is divided into three main components:

### 1. 🖥 Backend (`/backend`)
A robust RESTful API built with **Laravel**. It handles:
- Authentication and User Management.
- Job Postings and Applications.
- Candidate CV management.
- Database migrations and business logic.

### 2. 👔 Client Frontend (`/Client/jobgate`)
The main user interface for job seekers and recruiters, built with **Angular**.
- Job search and filtering.
- Profile management for candidates.
- Recruiter dashboard for managing offers.
- Responsive design with Tailwind CSS.

### 3. ⚙ Admin Dashboard (`/Admin`)
An administrative interface built with **Angular** to manage the platform's data.
- User oversight.
- Content management.
- Platform analytics.

## 🚀 Getting Started

### Prerequisites
- PHP 8.x & Composer (for Backend)
- Node.js & npm (for Frontend)
- MySQL Database

### Installation

#### Backend
1. `cd backend`
2. `composer install`
3. `cp .env.example .env` (Configure your database)
4. `php artisan key:generate`
5. `php artisan migrate`

#### Frontend (Admin & Client)
1. `cd Admin` (or `cd Client/jobgate`)
2. `npm install`
3. `npm start`

## 🛠 Tech Stack
- **Backend:** Laravel (PHP)
- **Frontend:** Angular, TypeScript
- **Styling:** Tailwind CSS, CSS3
- **Database:** MySQL
