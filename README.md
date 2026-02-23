# 🌍 GeoBeneficiary Audit System (GBAS)

## 1️⃣ 📌 Description

GeoBeneficiary Audit System (GBAS) is a district-wise geospatial monitoring platform designed to track and verify housing scheme beneficiaries using GPS and audit data.

The system dynamically retrieves beneficiary records based on district and taluk selection, executes stored procedures for audit verification, and visualizes beneficiary locations on an interactive map.

This project simulates a real-world government monitoring system with:

* District-partitioned database architecture
* Dynamic SQL execution via Stored Procedures
* GPS-based audit tracking
* Interactive map visualization

---

# 2️⃣ 📸 Demo Screenshots

### 🗺️ Beneficiary Map View

Displays beneficiaries using GPS coordinates with marker popups.

### 🏢 District & Taluk Selection

Dynamic dropdown filtering for districts and taluks.

### 📊 Audit Details API Response

Audit status, image path, video path, and audit dates retrieved via Stored Procedure.

### 🧩 Entity Relationship Diagram

Below is the ERD of the system:

![ERD Diagram](A_diagram_of_an_Entity-Relationship_Diagram_\(ERD\)_.png)

---

# 3️⃣ ✨ Key Features

* 🗺️ Interactive Map Visualization using Leaflet.js
* 🏢 District → Taluk dynamic selection
* 📡 GPS-based beneficiary tracking
* ⚙️ Stored Procedure execution for audit data
* 🧠 Dynamic district-wise table handling
* 🔄 REST API using FastAPI
* 🗄️ SQL Server integration with SQLAlchemy
* 📊 JSON-based API responses

---

# 4️⃣ 🛠 Technology Stack

## 💻 Frontend

* HTML5
* CSS3
* JavaScript
* Leaflet.js

## ⚙ Backend

* FastAPI (Python)
* SQLAlchemy
* Uvicorn

## 🗄 Database

* Microsoft SQL Server
* Stored Procedures
* Dynamic SQL
* District-partitioned tables

---

# 5️⃣ 🏗 System Architecture

```text
Frontend (HTML + JS + Leaflet)
        ↓
FastAPI REST API
        ↓
Stored Procedure (Dynamic SQL)
        ↓
District-Specific Tables
        ↓
Hut_GpsVacant (GPS + Audit Data)
        ↓
JSON Response
        ↓
Map Rendering
```

---

# 6️⃣ 🗂 Database Design & Entity Relationship Diagram

## 🔹 Core Tables

### RGH_DistrictMaster

* DistrictCode (PK)
* DistrictName_Eng

### RGH_TalukMaster

* TalukCode (PK)
* TalukName_Eng
* DistrictCode (FK)

### {District}_Benf (Dynamic Table)

* DistrictCode
* BenfCode (PK)
* apprno
* adminapr

### {District}_AdminApr

* ClientApproval (PK)

### Hut_GpsVacant

* DistrictCode
* BenfCode
* U_Lat
* U_Long
* AudDate
* AudStatus
* U_Img
* U_VideoPath

---

## 🔗 Relationships

* One District → Many Taluks
* One District → Many Beneficiaries
* Beneficiary → Admin Approval
* Beneficiary → GPS & Audit Data

---

# 7️⃣ 🗄 Database Setup

1. Install Microsoft SQL Server.
2. Create database:

```sql
CREATE DATABASE Testbenificiary;
```

3. Restore or create required tables:

   * RGH_DistrictMaster
   * RGH_TalukMaster
   * Hut_GpsVacant
   * District-wise Benf tables
   * District-wise AdminApr tables

4. Create Stored Procedure:

```sql
EXEC SP_Get_Audit_Details @DistrictCode = 2, @BenfCode = 1234
```

---

# 8️⃣ ▶ Running the Server

## 🔹 Backend Setup

1. Create virtual environment:

```bash
python -m venv venv
```

2. Activate environment:

```bash
venv\Scripts\activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Run FastAPI server:

```bash
uvicorn app.main:app --reload
```

Server runs at:

```
http://127.0.0.1:8000
```

---

## 🔹 Frontend

Simply open `index.html` in browser
OR run using Live Server in VS Code.

---

# 9️⃣ 🚀 Project Highlights

* ✅ Real-world Government System Simulation
* ✅ District-wise dynamic database partitioning
* ✅ Stored Procedure-based dynamic SQL
* ✅ GPS-based geospatial visualization
* ✅ Clean REST API design
* ✅ Production-scalable architecture

---

# 🔮 Future Enhancements

* 🔐 JWT Authentication & Role-based Access
* 📊 District Performance Dashboard
* 📄 PDF / Excel Report Generation
* 📍 Marker clustering & heatmap
* ☁ Docker + Cloud Deployment

---

# 📬 Contact

👩‍💻 Developer: Simran Nadaf
🎓 Role: Backend / Cloud-Native Developer

🌐 GitHub: (Add your link)
💼 LinkedIn: (Add your link)
📧 Email: (Add your email)

---

⭐ If you found this project helpful, feel free to star the repository!

---
