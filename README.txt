MO DOCTOR - FINAL HTML PANELS PACKAGE
====================================

Files included:
1. index.html    -> Admin & City Sub-Admin Panel (Master Control, UPI QR Scanner + Bank Details, UTR Payment Verify, Date-to-Date CSV Report, JSON Backup/Restore)
2. staff.html    -> Beat Staff App (Mobile + 4-Digit PIN login, Token/Time update + WA Bill)
3. hospital.html -> Hospital Panel (Mobile + 4-Digit PIN login, Token Desk + Add/Manage Doctors)

HOW TO ENABLE LIVE SYNC (FREE FIREBASE):
1. Go to https://console.firebase.google.com/ and create a project.
2. Open Build -> Realtime Database -> Create Database (Test Mode).
3. Copy your Database URL (e.g. https://your-project-default-rtdb.firebaseio.com).
4. Paste it in `const FIREBASE_DB_URL = "";` at the top of `<script>` in ALL 3 HTML files.

DEFAULT DEMO LOGINS:
- Super Admin (index.html): Mobile 9777944686 | PIN 1234
- City Sub-Admin (index.html): Angul 1100 | Cuttack 2200 | Bhubaneswar 3300
- Hospital Panel (hospital.html): Medi Care Hospital (Angul) | Mobile 9777944686 | PIN 1234
- Staff App (staff.html): Angul Beat 1 | Mobile 9000000001 | PIN 1001
