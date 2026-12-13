# AdmitSchool – Full Multi-Phase Frontend Project

A multi-module school admission management demonstration built with HTML5, CSS3 and vanilla JavaScript.

## Included modules

1. Dashboard – live counts calculated from saved application records.
2. Student Management – add, edit, delete, search and export student records.
3. Applications – create, search, filter, view, edit, approve and reject applications.
4. Admissions – list approved applications; approving an application creates a student record.
5. Documents – upload small PDF/JPG/PNG files, download, verify and delete them.
6. Classes & Courses – manage grade names, capacity and annual fees.
7. Fee Management – create fee entries and mark them paid/unpaid (simulation only).
8. Entrance Exams – enter marks and dates.
9. Merit List – rank applicants using their highest exam percentage.
10. Reports – export CSV reports for major modules.
11. Settings – configure school information and download a JSON backup.
12. Responsive layout – sidebar adapts to mobile screens.

## Run in VS Code

1. Extract `AdmitSchool_Full.zip`.
2. Open the extracted `AdmitSchool_Full` folder in VS Code.
3. Open `index.html` in Chrome, or install/use the VS Code Live Server extension.
4. Internet access is needed for Google Fonts and Font Awesome icons. Core features and styling are local.

## Data persistence

Records are saved in the browser's LocalStorage under `admitschool_full_v1`. Data is specific to the browser and device. Use Settings → Download JSON Backup to export a backup. Reset All Demo Data restores sample records.

## Important limitations

This is a fully interactive frontend demonstration, not a production-ready school information system. It does not have a server/database, secure authentication, multi-user access, real email/SMS notifications, real payment gateway, or server-side document storage. LocalStorage is not secure for sensitive student records. Uploaded files are limited to approximately 1 MB to reduce the risk of filling browser storage. Do not use real student personal data in this demo.

## Suggested production upgrade

For real deployment, add a backend (e.g. Node.js/Express or PHP), MySQL database, secure password hashing and role-based authorization, server-side validation, encrypted/private document storage, audit logs, backups and a payment gateway integration.
