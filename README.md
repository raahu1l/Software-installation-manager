<div align="center">

# 💻 SoftManager

**A desktop app to track software installed across multiple systems**

[![Java](https://img.shields.io/badge/Java-Swing-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.java.com/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![JDBC](https://img.shields.io/badge/JDBC-Connectivity-007396?style=for-the-badge&logo=openjdk&logoColor=white)](https://docs.oracle.com/javase/tutorial/jdbc/)

</div>

---

## 📖 Description
SoftManager is a Software Inventory Management System built with Java Swing, JDBC, and MySQL. It lets users record software across multiple systems, track version changes, and monitor activity from one desktop interface.

## 🖥️ Screenshots

### 1. Dashboard
![Dashboard](./screenshots/Dashboard.png)

### 2. Inventory
![Inventory](./screenshots/Inventory.png)

### 3. Add Software
![Add Software](./screenshots/addSoftware.png)

### 4. Device View
![Device View](./screenshots/device.png)

### 5. Version History
![Version History](./screenshots/version.png)

### 6. Activity Logs
![Activity Logs](./screenshots/logs.png)

### 7. Export CSV
![Export](./screenshots/export.png)

## ❗ Problem
Keeping track of what software is installed on which machine, and which version, usually ends up in scattered spreadsheets or nowhere at all. This app keeps every installation in one database, with search, version history, and an activity trail.

## 📱 Features
- **Authentication:** login and registration
- **Inventory management:** add, update, delete, and search software in real time
- **Device-wise view:** filter software by individual system
- **Pin and notes:** pin important software and attach developer notes
- **Version history:** previous details are saved automatically on every update
- **Activity logs:** login, logout, and software add, update, and delete events
- **Dashboard analytics:** total packages, package types, registered systems, pinned and recent software, category breakdown
- **CSV export:** export the full inventory for reports or backup

## 🧠 How It Works
1. Register and log in.
2. Add software with its name, version, developer, category, system, install date, and notes.
3. Browse, search, pin, update, or delete records from the inventory, or filter them by device.
4. Every update stores the old details in version history, and key actions are written to the activity log.
5. The dashboard summarizes the inventory, and CSV export saves a copy.

## 🛠️ Tech Stack
| Layer | Technology |
|------|-----------|
| Frontend | Java Swing |
| Backend | Java, JDBC |
| Database | MySQL |
| Deployment | Desktop (runs locally) |

## 🏗️ Architecture
```
src/
├── Authentication/    # Login and registration
├── Dashboard/         # Overview and analytics
├── Inventory/         # Software records and search
├── Device View/       # Per-system software view
├── Version History/   # Update history
├── Activity Logs/     # User activity tracking
├── Database/          # JDBC connection
└── Theme/             # UI styling
```

MySQL tables: `users`, `software`, `activity_logs`, `update_history`.

## 🚀 Getting Started

### Prerequisites
- JDK 8+
- MySQL
- IntelliJ IDEA or VS Code

### Setup
```bash
git clone https://github.com/raahu1l/Software-installation-manager.git
cd Software-installation-manager
```
1. Import the project into your Java IDE.
2. Create a MySQL database and import the schema:
```bash
mysql -u root -p <database_name> < finalManager.sql
```
3. Update the database credentials (see below).
4. Run the application.

### Database Configuration
Update the credentials in the connection class inside `Database/`:
```java
private static final String URL = "jdbc:mysql://localhost:3306/<database_name>";
private static final String USER = "root";
private static final String PASSWORD = "your_password";
```

## 📄 License
MIT

---

## 👨‍💻 Author

**Rahul Walawalkar**

GitHub: [@raahu1l](https://github.com/raahu1l)

Developed with curiosity, continuous learning, and the assistance of AI tools throughout implementation and debugging.

Thanks for stopping by! I hope you enjoy exploring this project as much as I enjoyed building it.

⭐ If you like this project or find it useful, consider giving it a star!