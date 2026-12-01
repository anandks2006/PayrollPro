# PayrollPro

PayrollPro is a Python desktop payroll-management application built with **PyQt6** and **SQLite**. The codebase includes payroll calculations, employee and attendance data management, PDF payslip generation, spreadsheet import, automated backups, and optional LAN-based synchronization.

> **Data and privacy:** Payroll databases, backups, employee exports, payslips, and local sync configuration are runtime data. They are intentionally excluded from this source repository. Do not commit real employee records, bank details, statutory identifiers, credentials, or production database files.

## Features

- Desktop interface built with PyQt6
- Payroll calculations for earnings, allowances, overtime, and deductions
- Employee, attendance, company, and wage-category data stored in SQLite
- PDF payslip generation
- Excel/CSV import support
- Local database backup and worker-data export
- LAN discovery and host/client synchronization using Flask and Requests

## Repository layout

| File | Responsibility |
|---|---|
| `app.py` | Desktop application and UI |
| `payroll_engine.py` | Payroll calculations |
| `database.py` | SQLite data-access layer |
| `schema.py` | Data models and database schema |
| `lan_sync.py` | LAN host/client discovery and role selection |
| `sync_server.py` | Flask synchronization server |
| `sync_client.py` | Client for synchronization requests |
| `db_sync.py` | Database synchronization support |
| `db_cache.py` | Database cache |
| `pdf_generator.py` | PDF payslip generation |
| `import_excel.py` | Spreadsheet import |
| `backup_manager.py` | Local backup and worker-data export |
| `server_config.py` | Local server connection configuration |
| `start.bat` | Windows startup helper |
| `requirements.txt` | Python dependencies |

## Requirements

- Python 3.10 or newer
- Windows is the documented launch target; other platforms may require adjustments

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## Run

From the repository directory:

```bash
python app.py
```

On Windows, `start.bat` is also provided as a startup helper.

## LAN synchronization

The project contains a UDP discovery and Flask/Requests synchronization path for instances operating on the same local network. Review the network configuration and firewall rules for your environment before enabling LAN mode. Do not expose the synchronization service directly to the public internet.

## Local data files

The application creates or uses local runtime files such as:

- `payroll.db` — primary SQLite database
- `backup.db` — local backup database
- SQLite WAL/SHM sidecar files
- `server_config.json` and other local sync metadata
- generated payslips and worker exports

These files should remain local and must not be committed. Back up production data securely and separately from source control.

## Project status

This repository documents the current source layout and intended application workflow. Feature descriptions are not a security certification or a guarantee of production readiness. Validate payroll rules, statutory calculations, backup recovery, and LAN synchronization against your actual deployment requirements before relying on the application for payroll processing.
