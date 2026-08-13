# CampusCare - Campus Complaint & Service Tracker

## Features
- Student registration/login and role-based admin login
- Complaint creation, viewing, editing/deleting
- Categories: Wi-Fi, Classroom, Hostel, Laboratory, Maintenance, Cleanliness
- Status workflow: Pending -> In Progress -> Resolved
- Priority levels
- Search and category/status/priority filtering
- Image evidence upload
- Location/room tagging
- Complaint upvoting
- Complaint timeline/progress updates
- Admin dashboard and category analytics
- Responsive UI
- SQLite database

## Requirements
- Node.js 18+ recommended

## Run
Open a terminal in the project root:

```bash
npm install
npm run install-all
npm run dev
```

Frontend: http://localhost:5173
Backend: http://localhost:5000

## Demo accounts
Student:
student@campus.com
student123

Admin:
admin@campus.com
admin123

## Production
Build frontend:
```bash
npm run build --prefix client
```

Set `VITE_API_URL` to your deployed API URL when building the frontend.

For a real production system, replace the demo plaintext passwords with bcrypt/argon2 hashing, use HTTPS, secure cookies or short-lived tokens, and a managed database/storage service.
