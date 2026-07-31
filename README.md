# PayrollPro 💼

PayrollPro is a professional, native desktop payroll management application built using **Python** and **PyQt6**. It features a modern, eye-catching glassmorphic dark-theme UI with electric blue highlights, dynamic animations, and high performance.

The application includes automated backup scheduling, intelligent payroll calculations, bulk PDF pay slip generation, Excel/CSV imports, and an advanced **LAN Auto-Discovery & Sync** engine that elects hosts and clients automatically on the same network to synchronize databases.

---

## 🌟 Key Features

- **Modern Dark-Themed GUI**: Built with PyQt6, featuring a tailored visual theme, card layouts, micro-animations, and styled widgets.
- **LAN Auto-Discovery & Sync**: Uses UDP broadcast beacons to automatically discover other running instances on the LAN:
  - Elects the first machine running the app as the **Host** server.
  - Automatically configures subsequent machines as **Clients** pointing to the host database.
  - Transparent SQLite database synchronization over Flask/Requests APIs.
- **Automated Backup System**: Maintains rolling database snapshots (`backup.db`) and handles recovery and safe updates to prevent database corruption.
- **Smart Payroll Engine**: Custom salary calculations based on attendance, worker categories, skill wages, allowances, and deductions.
- **Bulk PDF Payslip Generator**: Generates professional PDF payslips individually or in bulk using `fpdf2`.
- **Excel & CSV Importing**: Easily import worker rosters and attendance sheets using `openpyxl`.
- **SQLite Database Backend**: Fast, lightweight, and reliable local relational database with zero-setup configuration.

---

## 📁 Project Structure

Here is an overview of the key files in the repository:

- 🖥️ **[app.py](file:///c:/Users/anand/OneDrive/Desktop/salary/app.py)**: The main PyQt6 GUI desktop application and interface logic.
- ⚙️ **[payroll_engine.py](file:///c:/Users/anand/OneDrive/Desktop/salary/payroll_engine.py)**: Handles payroll, deductions, gross pay, net pay, and summary calculations.
- 📂 **[database.py](file:///c:/Users/anand/OneDrive/Desktop/salary/database.py)**: Database interface layer containing queries for workers, attendance, companies, and settings.
- 🗄️ **[schema.py](file:///c:/Users/anand/OneDrive/Desktop/salary/schema.py)**: Defines SQLite tables and schema definitions for workers, skill levels, configurations, and records.
- 📡 **[lan_sync.py](file:///c:/Users/anand/OneDrive/Desktop/salary/lan_sync.py)**: Negotiates standalone/host/client roles via UDP broadcasts on startup.
- 🖥️ **[sync_server.py](file:///c:/Users/anand/OneDrive/Desktop/salary/sync_server.py)**: Flask API server enabling host machine to serve database sync requests.
- 🛰️ **[sync_client.py](file:///c:/Users/anand/OneDrive/Desktop/salary/sync_client.py)**: API client for fetching and updating database state from the host.
- 📑 **[pdf_generator.py](file:///c:/Users/anand/OneDrive/Desktop/salary/pdf_generator.py)**: PDF payslip renderer utilizing `fpdf2`.
- 📊 **[import_excel.py](file:///c:/Users/anand/OneDrive/Desktop/salary/import_excel.py)**: Excel parsing utilities with `openpyxl` support.
- 💾 **[backup_manager.py](file:///c:/Users/anand/OneDrive/Desktop/salary/backup_manager.py)**: Handles background database backups and recovery.
- ⚙️ **[server_config.py](file:///c:/Users/anand/OneDrive/Desktop/salary/server_config.py)**: Configurations for synchronization and Flask services.
- ⚡ **[start.bat](file:///c:/Users/anand/OneDrive/Desktop/salary/start.bat)**: Windows batch script that requests admin privileges, verifies Python dependencies, and starts the application.
- 📝 **[requirements.txt](file:///c:/Users/anand/OneDrive/Desktop/salary/requirements.txt)**: List of Python dependencies.

---

## 🛠️ Requirements & Installation

1. Ensure you have **Python 3.10+** installed on your system.
2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### Dependencies:
- **PyQt6**: For the high-performance desktop user interface.
- **flask**: Runs the LAN synchronization server.
- **requests**: Used by clients to connect to the Flask synchronization server.
- **fpdf2**: Renders professional PDF payslips.
- **openpyxl**: Reads Excel data sheets.

---

## 🚀 Running the Application

### Option 1: Double-click `start.bat` (Recommended on Windows)
Simply double-click the `start.bat` script. It will automatically:
1. Request Administrator privileges (required for certain LAN discovery operations).
2. Install any missing python dependencies from `requirements.txt`.
3. Launch `app.py`.

### Option 2: Running directly from terminal
Open your terminal in the project directory and run:
```bash
python app.py
```

---

## 🌐 LAN Mode & Database Syncing

When the application starts:
1. It listens on the network interface for active hosts using a discovery port.
2. If no host responds, this machine elects itself as the **Host** and starts the local synchronization server (`sync_server.py`) in the background.
3. If a host is already running, it elects itself as a **Client** and synchronizes state with the host server.
4. If no network is available, it defaults to **Standalone** mode.
