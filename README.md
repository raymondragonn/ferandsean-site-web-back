# Fer & Sean Wedding RSVP API

Small PHP API that stores RSVP answers from the [Fer & Sean wedding website](https://github.com/raymondragonn/WeddingWebsite-FerAndSean) in MySQL and emails a notification for each new guest.

**Category:** Work · Client project, team work
**Status:** Completed
**Stack:** PHP · PDO · MySQL · PHPMailer

## Features

- `POST /index.php` validates the RSVP JSON (name, last name, phone, attendance, Friday / Saturday attendance, song suggestion) and inserts it into the `invitados` table
- Sends an email notification over SMTP with PHPMailer after each new RSVP
- `GET /index.php` returns the stored guest list as JSON
- CORS headers and preflight handling for the separate frontend

## Getting started

Requires PHP and MySQL.

```bash
mysql -u <user> -p < create_table.sql   # creates the boda_invitaciones database and invitados table
php -S localhost:8000
```

Database connection settings live in `config.php`. The SMTP login is read from the environment variables `SMTP_USER` and `SMTP_PASS` (e.g. `SMTP_USER=... SMTP_PASS=... php -S localhost:8000`, or `SetEnv` in Apache/.htaccess on the host).

## Credits

Team project. Original repository: [Scurvybelt/BackEndFer-Sean](https://github.com/Scurvybelt/BackEndFer-Sean).
