# 🏥 Hospital Database Management System

A relational database design project for managing hospital operations — patients, doctors, departments, rooms, staff, billing, and medical records — built in **SQL (MySQL syntax)**.

This repository contains the full database design lifecycle: conceptual **ER diagram**, **logical mapping**, **SQL schema (DDL)**, and supporting documentation (PowerPoint presentation).

---

## 📁 Repository Contents

| File | Description |
|---|---|
| `code` / `code.txt` | SQL script containing all `CREATE DATABASE` / `CREATE TABLE` statements |
| `er.jpg` | Entity-Relationship (ER) diagram of the database |
| `mapping.png` | Logical mapping of the ER diagram into relational tables |
| `schema` | Database schema file |
| `HOSPITAL POWER POINT.pptx` | Project presentation slides |
| `LICENSE` | MIT License |

---

## 🧩 Entity-Relationship (ER) Diagram

The full visual ER diagram is available in [`er.jpg`](./er.jpg). Below is a Mermaid representation of the same structure for quick reference:

```mermaid
erDiagram
    DEPARTMENTS ||--o{ DOCTORS : "employs"
    DEPARTMENTS ||--o{ ROOMS : "contains"
    DEPARTMENTS ||--o{ STAFF : "employs"
    DEPARTMENTS ||--o{ DEPARTMENT_CONTACTS : "has"

    PATIENTS ||--o{ PATIENT_CONTACTS : "has"
    PATIENTS ||--o{ BILLS : "generates"
    PATIENTS ||--o{ MEDICAL_RECORDS : "owns"
    PATIENTS }o--o{ DOCTORS : "treated_by (via TREATS)"

    DOCTORS ||--o{ DOCTOR_CONTACTS : "has"
    DOCTORS ||--o{ MEDICAL_RECORDS : "writes"

    DEPARTMENTS {
        int Department_ID PK
        string Name
        string Location
    }
    PATIENTS {
        int Patient_ID PK
        string First_Name
        string Last_Name
        char Gender
        date Date_of_Birth
        string Address
    }
    DOCTORS {
        int Doctor_ID PK
        string First_Name
        string Last_Name
        string Specialization
        int Years_of_Experience
        int Department_ID FK
    }
    ROOMS {
        int Room_ID PK
        string Room_Type
        int Room_Capacity
        string Status
        int Department_ID FK
    }
    STAFF {
        int Staff_ID PK
        string Role
        decimal Salary
        int Department_ID FK
    }
    PATIENT_CONTACTS {
        string Contact_Info PK
        int Patient_ID PK_FK
    }
    DEPARTMENT_CONTACTS {
        string Contact_Info PK
        int Department_ID PK_FK
    }
    DOCTOR_CONTACTS {
        string Contact_Info PK
        int Doctor_ID PK_FK
    }
    BILLS {
        int Bill_ID PK
        date Date_of_Issue
        decimal Amount
        string Payment_Method
        string Status
        int Patient_ID FK
    }
    MEDICAL_RECORDS {
        int Record_ID PK
        string Diagnosis
        string Prescriptions
        date Date_of_Record
        int Doctor_ID FK
        int Patient_ID FK
    }
    TREATS {
        int Treat_ID PK
        date Treat_Date
        int Doctor_ID FK
        int Patient_ID FK
    }
```

> 📷 See the original hand-drawn/diagram version in [`er.jpg`](./er.jpg).

---

## 🗺️ Logical Mapping

The ER diagram was mapped into relational tables following standard ER-to-relational mapping rules:

- **Strong entities** (`Departments`, `Patients`, `Doctors`, `Rooms`, `Staff`, `Bills`, `Medical_Records`) → mapped directly to tables with their own primary key.
- **Multivalued attributes** (contact info for patients, doctors, and departments) → mapped into separate tables (`Patient_Contacts`, `Doctor_Contacts`, `Department_Contacts`) with a composite primary key of `(Contact_Info, <Entity>_ID)`.
- **1:N relationships** (Department → Doctors, Department → Rooms, Department → Staff) → implemented as a foreign key on the "many" side referencing `Department_ID`.
- **M:N relationship** between `Doctors` and `Patients` (treatment) → mapped into an associative/junction table `Treats`, with its own surrogate key `Treat_ID` and a `UNIQUE` constraint on `(Doctor_ID, Patient_ID, Treat_Date)` to prevent duplicate treatment records.
- **Medical_Records** acts as a relationship table between `Doctors` and `Patients` that also carries its own attributes (diagnosis, prescriptions, date), so it's implemented as its own table with two foreign keys.

The full visual mapping diagram is available in [`mapping.png`](./mapping.png).

---

## 🗄️ Database Schema (Tables)

| Table | Purpose | Key Relationships |
|---|---|---|
| `Departments` | Hospital departments (e.g. Cardiology, ICU) | Referenced by Doctors, Rooms, Staff, Department_Contacts |
| `Patients` | Patient personal details | Referenced by Patient_Contacts, Bills, Medical_Records, Treats |
| `Doctors` | Doctor personal & professional details | FK → Departments; referenced by Doctor_Contacts, Medical_Records, Treats |
| `Rooms` | Hospital rooms and their status | FK → Departments |
| `Staff` | Non-doctor hospital staff | FK → Departments |
| `Patient_Contacts` | Patient phone/email (multivalued) | FK → Patients |
| `Department_Contacts` | Department phone/email (multivalued) | FK → Departments |
| `Doctor_Contacts` | Doctor phone/email (multivalued) | FK → Doctors |
| `Bills` | Patient billing/invoices | FK → Patients |
| `Medical_Records` | Diagnosis & prescription history | FK → Doctors, Patients |
| `Treats` | M:N link between doctors and patients (treatment events) | FK → Doctors, Patients |

---

## ⚙️ Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/mhmadalktoul/database_proooo.git
   cd database_proooo
   ```
2. Open a MySQL client (MySQL Workbench, CLI, phpMyAdmin, etc.).
3. Run the script:
   ```bash
   mysql -u root -p < code.txt
   ```
4. The `hospital` database and all 11 tables will be created and ready to populate with data.

---

## 🛠️ Tech Stack

- **Database:** MySQL
- **Design tools:** ER Diagram + Relational Mapping (see `er.jpg`, `mapping.png`)
- **Documentation:** PowerPoint (`HOSPITAL POWER POINT.pptx`)

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

---

## 👤 Author

**Mohamad Al-Ktoul** — [@mhmadalktoul](https://github.com/mhmadalktoul)
