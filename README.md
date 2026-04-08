# 🏥 Clinic Appointment & Diagnostics Platform – ER Diagram

## 📌 Overview

This project designs a database ER diagram for a clinic system that manages patients, doctors, appointments, consultations, diagnostic tests, reports, and payments.

## 🎯 Key Features
- Patients can book appointments with doctors
- Appointments may lead to consultations
- Doctors can prescribe multiple diagnostic tests
- Tests generate reports through labs
- Doctors are linked to clinics, specialties, and availability
- Payments handled for appointments and consultations

## 🧠 Design Highlights
- Clear separation between **APPOINTMENT** and **CONSULTATION**
- **PRESCRIBED_TEST** acts as a junction for multiple tests per consultation
- **REPORT** is generated independently via labs
- **DOCTOR_SPECIALTY** supports multiple specialties per doctor
- **DOCTOR_AVAILABILITY** helps in scheduling logic
- **PAYMENT** designed to support flexible billing

## 🔗 Core Relationships
| Relationship | Description |
| --- | --- |
| Patient → Appointments | 1:N |
| Doctor → Appointments | 1:N |
| Appointment → Consultation | 1:1 / optional |
| Consultation → Prescribed Tests | 1:N |
| Test → Prescribed Tests | 1:N |
| Prescribed Test → Report | 1:1 |
| Lab → Reports | 1:N |

## 🖼️ ER Diagram 
![ER Diagram](./er-diagram.png)

## 🙌 Summary
A clean and scalable database design for managing clinic operations including scheduling, consultations, diagnostics, and payments.
