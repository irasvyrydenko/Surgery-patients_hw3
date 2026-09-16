# Surgery Patients (Database HW3)

A Spring MVC app for managing hospital patients, their surgeries, and their
hospital stays. Built from the [Spring MVC Database
Template](https://github.com/stpavliuk/flights-db-hw-3)-style starter, with
the generic `Item` entity replaced by a small hospital domain.

## Stack

- Java 21+
- Gradle
- Spring Boot
- Spring Data JDBC
- Thymeleaf
- Liquibase
- MySQL

## Domain / Schema

Defined in [0_schema.sql](src/main/resources/db/changelog/0_schema.sql):

- **patient** — `patient_id`, first/last name, date of birth, gender, blood type
- **surgery** — a procedure performed on a patient (`patient_id` FK, procedure
  type, operation room, start/end time)
- **hospital_stay** — a patient's stay on a ward (`patient_id` FK, bed/room
  number, admission/discharge date, diagnosis, anaesthesia type)
- **doctor** / **doctor_specialisations** — doctors and their specialisations
- **hospital_administration** / **hospital_administration_specialisations** —
  admin staff and their specialisations
- **other_staff** — remaining staff (role, shift type)
- **follow_up_appointment** — post-treatment follow-up appointments

Only `patient`, `surgery`, and `hospital_stay` currently have Java
entities/controllers/views wired up; the rest of the schema exists but isn't
exposed through the app yet.

## Project Structure

- [TemplateApplication.java](src/main/java/org/example/app/TemplateApplication.java): Spring Boot entry point
- [IndexController.java](src/main/java/org/example/app/IndexController.java): redirects `/` to `/patient`
- **patient** ([Patient.java](src/main/java/org/example/app/patient/Patient.java), [PatientController.java](src/main/java/org/example/app/patient/PatientController.java), [PatientRepository.java](src/main/java/org/example/app/patient/PatientRepository.java)): CRUD for patients, filtering by surgery type, and a per-patient medical summary view (total surgeries, last surgery date, total hospital stays)
- **surgery** ([Surgery.java](src/main/java/org/example/app/surgery/Surgery.java), [SurgeryController.java](src/main/java/org/example/app/surgery/SurgeryController.java), [SurgeryRepository.java](src/main/java/org/example/app/surgery/SurgeryRepository.java)): list/create surgeries for a given patient (`/patient/{patientId}/surgery`)
- **hospitalStay** ([HospitalStay.java](src/main/java/org/example/app/hospitalStay/HospitalStay.java), [HospitalStayController.java](src/main/java/org/example/app/hospitalStay/HospitalStayController.java), [HospitalStayRepository.java](src/main/java/org/example/app/hospitalStay/HospitalStayRepository.java)): list/create hospital stays for a given patient (`/patient/{patientId}/hospitalStay`)
- [0_schema.sql](src/main/resources/db/changelog/0_schema.sql): full schema
- [1_data.sql](src/main/resources/db/changelog/1_data.sql): seed dataset
- [templates/patient](src/main/resources/templates/patient), [templates/surgery](src/main/resources/templates/surgery), [templates/hospitalStay](src/main/resources/templates/hospitalStay): Thymeleaf pages

## Local Setup

Start the database:

```bash
docker compose up -d
```

This brings up a MySQL container named `template-app-mysql`, exposing MySQL
on `localhost:3307` with database `surgery-patients-hw3`, user `root`,
password `secret` — already matching the defaults in
`src/main/resources/application.properties`:

```properties
spring.datasource.url=${DB_URL:jdbc:mysql://localhost:3307/surgery-patients-hw3}
spring.datasource.username=${DB_USERNAME:root}
spring.datasource.password=${DB_PASSWORD:secret}
```

Or override with environment variables:

```bash
export DB_URL=jdbc:mysql://localhost:3307/surgery-patients-hw3
export DB_USERNAME=root
export DB_PASSWORD=secret
```

Run the project:

```bash
./gradlew bootRun
```

Open:

```text
http://localhost:8080
```

## Routes

- `/patient` — list patients (optionally filter with `?surgeryType=`)
- `/patient/create`, `/patient/{id}/edit` — register/edit a patient
- `/patient/{id}/summary` — medical summary (surgery + stay counts)
- `/patient/{patientId}/surgery`, `/patient/{patientId}/surgery/create` — surgeries for a patient
- `/patient/{patientId}/hospitalStay`, `/patient/{patientId}/hospitalStay/create` — hospital stays for a patient
