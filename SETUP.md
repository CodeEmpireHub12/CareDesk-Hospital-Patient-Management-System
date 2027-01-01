# Buyer installation guide

**Stack & Snacks | CareDesk | Windows 10/11**

This guide is for customers who received the separate application source package. The public GitHub showcase does not contain the installable source.

## 1. Free prerequisites

| Software | Purpose |
| --- | --- |
| [XAMPP for Windows](https://www.apachefriends.org/download.html) | Apache, PHP, MariaDB (MySQL-compatible), optional phpMyAdmin |
| Chrome, Edge or Firefox | Open the application |
| Windows PowerShell | One-time database installer |
| VS Code (optional) | Learn or edit the code |

Use a maintained PHP 8.4 XAMPP-compatible environment. Verified runtime: PHP 8.4.29, Apache 2.4.72, MariaDB 10.11.20. PHP extensions **PDO, pdo_mysql and mbstring** are required. Bootstrap is bundled locally. Node.js, npm, Composer, Python, MongoDB, PostgreSQL, paid API and AI integration are **not required**.

## 2. Install and start XAMPP

Install to C:\xampp or adapt paths. Start Apache and MySQL from XAMPP Control Panel. Verify http://localhost/ opens (use actual configured Apache port if different).

## 3. Extract purchased source

Extract to:

```text
C:\xampp\htdocs\BCA-all-projects\02-Hospital-Patient-Management-System
```

Check index.php, config.php, lookup.php, database/setup.php, database/schema.sql, database/seed.sql, assets/, lib/ and .htaccess files. A fresh package must not contain someone else's config.local.php, database backup or credentials.

## 4. Verify PHP

```powershell
cd "C:\xampp\htdocs\BCA-all-projects\02-Hospital-Patient-Management-System"
& "C:\xampp\php\php.exe" -v
& "C:\xampp\php\php.exe" -m | Select-String 'PDO|pdo_mysql|mbstring'
```

Enable a missing extension in the correct XAMPP php.ini, then restart Apache.

## 5. Database setup and demo seed

For a fresh local XAMPP using default database port 3306 and root with blank password **only if your own local instance is configured that way**:

```powershell
& "C:\xampp\php\php.exe" .\database\setup.php
```

For another port or a password-protected database, supply your own setup credentials for this PowerShell session:

```powershell
$env:CAREDESK_DB_PORT = "3307"
$env:CAREDESK_SETUP_USER = "root"
$credential = Read-Host "Your own database setup password" -AsSecureString
$env:CAREDESK_SETUP_PASSWORD = [System.Net.NetworkCredential]::new("", $credential).Password
try {
    & "C:\xampp\php\php.exe" .\database\setup.php
} finally {
    Remove-Item Env:\CAREDESK_SETUP_PASSWORD -ErrorAction SilentlyContinue
    Remove-Item Env:\CAREDESK_SETUP_USER -ErrorAction SilentlyContinue
    Remove-Item Env:\CAREDESK_DB_PORT -ErrorAction SilentlyContinue
    $credential.Dispose()
}
```

The setup account needs database/table/user provisioning privileges. The installer automatically creates **ss_hospital_02** and 12 relational tables (staff, departments, doctors, patients, appointments, beds, admissions, invoices, payments, settings, audit_log, login_attempts), seeds fictional data on a fresh database, creates a restricted application DB user, and writes config.local.php. Repeat installation preserves existing configuration and data. No separate seed command is required. Optional phpMyAdmin: http://localhost/phpmyadmin/ (adapt Apache port).

## 6. Create first administrator

Open:

```text
http://localhost/BCA-all-projects/02-Hospital-Patient-Management-System/
```

Use the configured Apache port. Create your own admin name, email and strong password. Public signup closes after the first administrator. No shared seller password. Admin > Staff allows creation of Receptionist and Doctor accounts; link a Doctor role to a doctor record.

## 7. Verify installation

- Dashboard displays fictional data (10 patients, 6 doctors, 12 beds, 8 appointments, 3 admissions, 5 invoices).
- Add a fictional patient, book an appointment, check in and complete it.
- Allocate an available bed, discharge, and verify occupancy.
- Create an invoice, record a simulated partial payment and check balance.
- Filter reports by date/department, export CSV, try light/dark mode.
- Receptionist cannot access Admin-only staff and reports pages.

Use fictional records only; this is an educational demo, not a real hospital system or payment gateway.

## 8. Run next time

Start Apache/MySQL in XAMPP Control Panel, open the same URL and log in. No reinstall or reseed is needed. Back up your own files and DB before upgrades.

## 9. Troubleshooting

| Problem | Check |
| --- | --- |
| Server won't start | XAMPP logs and configured ports; don't stop unrelated services or delete databases. |
| Page not found | Exact folder, URL and Apache port. |
| Could not find driver | Enable PDO MySQL in your XAMPP PHP configuration. |
| Database not connected | MariaDB port and installer output. |
| Setup access denied | Correct authorized credentials and provisioning privileges. |
| No signup option | An admin already exists; log in with your own account. |
| No seed data | Check intended database; nonempty installations are intentionally preserved. |

Do not expose XAMPP/phpMyAdmin or this training app to the internet. Keep config.local.php, passwords, tokens and all sensitive records private. Send error text and version/port details to [Stack & Snacks support](https://t.me/StackAndSnacksSupportBot), never private credentials or patient data.

References: [Apache Friends FAQ](https://www.apachefriends.org/faq_windows.html) · [XAMPP downloads](https://www.apachefriends.org/download.html).
