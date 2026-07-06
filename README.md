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
