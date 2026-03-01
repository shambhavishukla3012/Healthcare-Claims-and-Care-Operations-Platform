# Healthcare-Claims-and-Care-Operations-Platform

A comprehensive, full-stack healthcare management platform that connects **Patients**, **Doctors**, and **Insurance Providers** into a unified web-based system.

This project demonstrates complete healthcare workflow management, including appointments, medical records, insurance processing, billing, COVID-19 tracking, real-time chat, analytics dashboards, and REST APIs, all built with Django.

> This README provides a full overview of the system architecture, features, and technical implementation.

---

# Overview

The Patient and Health Insurance Management System is designed to solve real-world healthcare coordination challenges, such as:

- Fragmented patient records  
- Appointment scheduling conflicts  
- Complex insurance claim processes  
- Manual billing errors  
- Lack of real-time communication  
- Poor transparency between stakeholders  

This platform centralizes healthcare operations into one secure, role-based web application.

---

# Key Objectives

- Provide unified healthcare management in one platform  
- Enable real-time patient–doctor communication  
- Simplify insurance subscription and claims processing  
- Prevent appointment double-booking  
- Track COVID-19 risk and hospital bed availability  
- Deliver role-based dashboards with analytics  
- Expose REST APIs for future mobile integration  

---

# User Roles

## Admin
- Full system control via Django Admin  
- Manage users, appointments, insurance, billing, and feedback  
- Moderate system data  

## Patient
- Book and manage appointments  
- View medical history  
- Subscribe to insurance packages  
- File and track claims  
- Chat with doctors  
- Pay bills  
- Complete COVID-19 assessments  
- Rate and review doctors  

## Doctor
- Manage availability schedule  
- Confirm, cancel, or complete appointments  
- Access patient medical history  
- Admit/discharge patients (COVID beds)  
- Group chat with other doctors  
- View ratings and feedback  

## Insurance Provider
- Create and manage insurance packages  
- Process insurance claims  
- View analytics dashboards  
- Provide quotes  
- Chat with patients  

---

# Core Features

## Appointment Management
- Smart booking system  
- Double-booking prevention (database-level constraints)  
- Appointment status workflow (Pending → Confirmed → Completed/Cancelled)  

## Medical Records
- Diagnosis and prescription tracking  
- Patient history per doctor  
- Secure record storage  

## Real-Time Chat
- Private patient–doctor messaging  
- Doctor group chat  
- AJAX polling (3-second intervals)  
- Read status & typing indicators  

## COVID-19 Management
- Risk assessment questionnaire  
- Automated risk-level scoring  
- Hospital bed tracking (General / ICU / Ventilator)  
- Patient admission and discharge system  
- COVID-related article publishing  

## Billing & Payments
- Automated bill generation per appointment  
- Insurance coverage calculations  
- Payment tracking  
- Balance due calculation  

## Insurance Management
- Insurance package comparison  
- Subscription tracking  
- Claim filing & approval system  
- Revenue analytics dashboard  

## Feedback System
- 1–5 star doctor ratings  
- Written reviews  
- Average rating calculation  
- Notification system  

## Theme Customization
- Light Mode  
- Dark Mode  
- Blue Theme  
- Green Theme  
(User preference stored per account)

---

# System Architecture

## Client Layer
- Bootstrap 5 UI  
- Django Templates  
- JavaScript + AJAX  
- Chart.js for analytics  

## Backend
- Django (Full MVC Architecture)  
- Django REST Framework  
- Role-Based Access Control  
- CSRF Protection  
- CAPTCHA Security  

## Database
- SQLite (Development)  
- PostgreSQL-ready for production  

---

# Application Modules (10 Django Apps)

- `accounts` – Authentication & profiles  
- `patients` – Medical history  
- `doctors` – Availability & profiles  
- `appointments` – Booking engine  
- `insurance` – Packages & claims  
- `billing` – Bills & payments  
- `chat` – Real-time messaging  
- `covid_tracker` – COVID management  
- `dashboard` – Role-based analytics  
- `feedback` – Ratings & notifications  

---

# Database Design

- 20 database models  
- AbstractUser with role-based extension  
- One-to-one profile models  
- Foreign key relationships across modules  
- Database-level integrity enforcement  

### Key Constraints
- Prevent double-booking  
- Prevent duplicate insurance subscriptions  
- Prevent duplicate feedback per appointment  

---

# Security Features

- Django PBKDF2 password hashing  
- CAPTCHA on login & registration  
- Role-based view protection  
- CSRF protection  
- ORM-based SQL injection prevention  
- XSS protection (template auto-escaping)  
- Session authentication  
- Token authentication for APIs  

---

# REST API Modules

- Authentication APIs  
- Doctor listing APIs  
- Appointment CRUD APIs  
- Insurance package APIs  
- COVID tracking APIs  
- Chat APIs  
- Billing APIs  

Designed for future mobile app integration.

---

# Project Statistics

- **10 Django Apps**  
- **20 Database Models**  
- **53 HTML Templates**  
- **190+ Project Files**  
- **7 API Modules**  
- Role-based dashboard system  
- AJAX-powered real-time chat  
- COVID management module included  

---

# Technology Stack

- Python 3.9+  
- Django 4.2+  
- Django REST Framework  
- Bootstrap 5  
- SQLite  
- Chart.js  
- django-simple-captcha  
- django-crispy-forms  
- Pillow  
- python-decouple  

---

# Design Decisions

- SQLite for development simplicity  
- AJAX polling instead of WebSockets (lighter setup)  
- AbstractUser with role field for unified authentication  
- Signals for automatic profile creation  
- Namespaced URLs across all apps  
- Console email backend for development  
- CSS variable-based theme switching  

---

# What This Project Demonstrates

This system showcases:

- Full-stack Django architecture  
- Complex relational database modeling  
- Role-based authentication & authorization  
- Real-time communication implementation  
- Healthcare workflow digitization  
- Insurance & billing logic handling  
- Scalable modular application structure  

