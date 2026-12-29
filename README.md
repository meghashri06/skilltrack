<div align="center">

![SkillTrack](readme-assets/banner.svg)

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

</div>

SkillTrack keeps a record of **what a student has achieved**: which certificates they have earned and which internships they have done, all in one place.

## ❓ The problem
Certificates and internship details end up scattered across phones, emails and folders, and are hard to collect when placements or reviews arrive.

## 🗂️ What you can track
| Record | Details stored |
| :-- | :-- |
| Student | Name, register number, email, phone, department, year, section, college |
| Certificate | Certificate name, issuing organization, issue date, certificate image |
| Internship | Company, role, start and end date, status, reference link |

## ⭐ Features
- Add, view, edit and delete students, certificates and internships
- Upload and preview certificate images
- Dashboard with career statistics

## 📸 Screenshots
<img width="1531" height="728" alt="image" src="https://github.com/user-attachments/assets/8157931e-384a-48d2-9f16-e8fdd62685c1" />
<img width="1535" height="730" alt="image" src="https://github.com/user-attachments/assets/dc258dbb-9939-49ce-bcc6-9232c06dd02e" />
<img width="1535" height="722" alt="image" src="https://github.com/user-attachments/assets/7ba8994c-4a0c-4990-b3e0-ba1922b67099" />
<img width="1534" height="717" alt="image" src="https://github.com/user-attachments/assets/40c23e4a-05aa-47da-bfcf-3b7761c08a25" />
<img width="1533" height="722" alt="image" src="https://github.com/user-attachments/assets/3d647142-b410-4b9b-b63d-60043f4a6020" />
<img width="1527" height="730" alt="image" src="https://github.com/user-attachments/assets/856f8c05-0857-4042-9e70-da507c8405e4" />

## 🏗️ How it is built
```mermaid
flowchart LR
A([⚛️ React app]) <--> B[🍃 Spring Boot REST API] <--> C[(🐬 MySQL)]
```

| Layer | Tools |
| :-- | :-- |
| Frontend | React, Vite, Axios, CSS |
| Backend | Java, Spring Boot, Spring Data JPA, Maven |
| Database | MySQL |

API routes: `/api/students`, `/api/certificates`, `/api/internships` (GET, POST, PUT, DELETE)

## ▶️ Run it
1. Create a MySQL database named `skilltrack_db` and set your own username and password in `src/main/resources/application.properties`.
2. Backend: `./mvnw spring-boot:run` (port 8080)
3. Frontend: `cd skilltrack-frontend && npm install && npm run dev`

---
Built by [Meghashri Chandrasekaran](https://github.com/meghashri06)
