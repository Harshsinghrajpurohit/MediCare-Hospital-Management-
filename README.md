🏥 MediCare — Hospital Management System

A full-stack hospital administration portal built with Django. Replaces manual record-keeping with a centralized admin dashboard for managing doctors, patients, appointments, and contact queries.

Features

Public site: Home, About, Contact (with query form)

Admin dashboard:


Doctor management (add/view/edit/delete)
Patient management (add/view/edit/delete)
Appointment scheduling (links a doctor + patient to a date/time)
Query inbox (unread/read contact messages)


Tech Stack

Python · Django (MVT) · SQLite · HTML/CSS/JS · Bootstrap 4

Data Models

Doctor              Patient              Appointment           Contact
─────────           ─────────            ─────────────         ─────────────
name                name                 doctor → FK            name, contact,
mobile               gender               patient → FK           email, subject,
special              mobile               date1, time1            message, isread
                     address

Appointment links Doctor + Patient via foreign keys. Contact.isread drives the unread/read query views.

Routes

RoutePurpose/ /about/ /contactPublic pages/login /logoutAdmin auth/admin_homeDashboard/add_doctor /view_doctor /edit_doctor/<id> /delete_doctor/<id>Doctor CRUD/add_patient /view_patient /edit_patient/<id> /delete_patient/<id>Patient CRUD/add_appointment /view_appointment /delete_appointment/<id>Appointments/unread_queries /read_queries /view_queries/<id>Query inbox

Run Locally

bashpython -m venv venv
venv\Scripts\activate        # Windows
pip install django
python manage.py migrate
python manage.py runserver

Visit http://127.0.0.1:8000 (admin at /login).

****Future Scope****
Patient/doctor self-login (not just admin)
Online appointment booking
Email/SMS reminders
PostgreSQL + deployment
