# Mail Web Application

A single-page email client built with Django, JavaScript, HTML, and CSS. Users can compose, send, read, archive, and reply to emails, all within a responsive interface.

## Overview
- Single-page-app (SPA) interface using JavaScript to manage views.
- User authentication: register, login, logout.
- Compose and send emails to other registered users.
- Inbox, Sent, and Archive mailboxes with dynamic email rendering.
- Mark emails as read/unread.
- Archive/unarchive emails.
- Reply to emails with pre-filled recipient, subject, and body.
- Emails are stored in the database; no real email servers are used.

## Getting Started
1. Download and unzip the project distribution code.
2. Open a terminal and navigate to the project directory.
3. Run migrations for the `mail` app:
   ```bash
   python manage.py makemigrations mail
   python manage.py migrate
   ```
4. Start the development server:
   ```bash
   python manage.py runserver
   ```
5. Open your browser and visit `http://127.0.0.1:8000/` to access the app.

## Usage
- Register or log in to access the email client.
- Use the navigation buttons to switch between Inbox, Sent, Archive, and Compose views.
- Compose new emails and send them to other registered users.
- Click on emails in any mailbox to view full content and take actions such as marking as read/unread, archiving/unarchiving, or replying.
- Replying to an email pre-fills the recipient, subject (with "Re:" added if needed), and original message in the body.
- Emails dynamically update without requiring full page reloads, thanks to JavaScript and the API.

## Project Structure
- `mail/`: Django app with models, views, URLs, and templates.
- `mail/static/mail/`: Contains JavaScript (`inbox.js`) and CSS (`styles.css`) for front-end interactivity and styling.
- `mail/templates/mail/`: HTML templates for inbox, email viewing, and composing.
- `project3/`: Django project configuration files.
- `manage.py`: Django management script.

## API Endpoints
- `GET /emails/<mailbox>`: Fetch all emails in a mailbox (Inbox, Sent, Archive).
- `GET /emails/<email_id>`: Fetch a single email by its ID.
- `POST /emails`: Send a new email with recipients, subject, and body.
- `PUT /emails/<email_id>`: Update an email’s read/unread or archived/unarchived status.

## Notes
- JavaScript is used to dynamically render emails and manage views.
- Emails are stored locally in the database; no actual email sending occurs.
- All API routes are CSRF-exempt for this project.
- Ensure your app dynamically updates mailboxes and emails without full page reloads.
