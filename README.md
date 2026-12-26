# Hotel Reservation System

A university team project for a Financial and Administrative Systems Analysis course at Latakia University, Faculty of Informatics Engineering. It covers the requirements specification (SRS) of a hotel booking system and an initial backend prototype.

## Planned features (from the SRS)

- **Guests:** browse available rooms, book and cancel reservations, submit complaints.
- **Receptionists:** review, accept or reject reservations and handle complaints.
- **Hotel manager:** manage staff, follow reports and statistics, create offers.

## Prototype

Built with Django, Django REST Framework and django-filter, using SQLite.

- Data models: `User`, `Room`, `Reservation`, `Complaint`
- REST endpoints for users, rooms, reservations and complaints
- Django admin registration for all models

> Status: early prototype, not ready to run or deploy as is. Authentication and permissions are not implemented.

## Repository contents

- `SRS Document.docx`: requirements specification (in Arabic)
- `Reservation/`: Django project

## Team

Hazem Kanani, Sandy Hilal, Omar Taha
