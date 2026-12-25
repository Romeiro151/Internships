# Student Internship Management

A relational database and a web application to manage student internships, built with **MySQL**, **PHP** and **HTML**. Students look for companies, trainers grade the internships of their students, and administrative staff manage students and internships.

University group project (group 18) in two parts: the database, and the web application that uses it.

## Contents

- [Features](#features)
- [Architecture](#architecture)
- [Database](#database)
- [Running the project](#running-the-project)
- [Project structure](#project-structure)
- [Security review](#security-review)
- [Known limitations](#known-limitations)
- [What this project taught](#what-this-project-taught)

## Features

| User | What they can do |
| :--- | :--- |
| **Student** | See the companies with places available this year, filter them by activity and location, and see their branches, contacts and transport |
| **Trainer** | See their own students and grade finished internships. The final grade is the average of four grades |
| **Administrative staff** | Create students, and create, edit and delete internships. Finished internships cannot be deleted |

## Architecture

```mermaid
flowchart LR
    B[Browser] --> L[login.php]
    L --> S[Student page]
    L --> T[Trainer page]
    L --> A[Administrative page]
    S --> D[BDEstagios.php]
    T --> D
    A --> D
    D --> M[(MySQL)]
```

The login sends each user to the correct page. `BDEstagios.php` has the classes that connect to the database and run the queries.

## Database

The database has **20 tables** connected by primary and foreign keys. The main ones are:
```mermaid
erDiagram
    COMPANY ||--o{ BRANCH : has
    BRANCH ||--o{ INTERNSHIP : receives
    STUDENT ||--o{ INTERNSHIP : does
    TRAINER ||--o{ INTERNSHIP : follows
    SCHOOL_CLASS ||--o{ STUDENT : includes
    COURSE ||--o{ SCHOOL_CLASS : has
```

Some rules are kept in the database itself:

| Element | Purpose |
| :--- | :--- |
| **4 triggers** | Reject a rating outside 1 to 5, or a start date after the end date |
| **2 procedures** | Register an internship after checking its data, and list the internships that start soon |
| **2 functions** | Average rating of a branch, and weighted grade of an internship |
| **4 views** | Reports such as the average grades by trainer, or by company and course |

## Running the project

With [XAMPP](https://www.apachefriends.org/):

1. Copy the files in `Parte 2` to a folder inside `htdocs`.
2. Start Apache and MySQL.
3. In phpMyAdmin, create a database called `SIEstagios` and import `SIEstagios.sql`.
4. Open `index.html` through `http://localhost`.

Example accounts, all with the password `pass123`: `joao.silva` (student), `ana.mendes` (trainer) and `helena.alves` (administrative staff). All the people and companies are fictional.

## Project structure

| Path | Content |
| :--- | :--- |
| `Parte 1/UMLToRel_Grupo18.sql` | Tables created from the UML model |
| `Parte 1/BackupBD_Grupo18.sql` | First version of the database with sample data |
| `Parte 2/SIEstagios.sql` | Final database |
| `Parte 2/BDEstagios.php` | Database connection and queries |
| `Parte 2/login.php` | Login |
| `Parte 2/estudante.php`, `consulta_estagios.php` | Student pages |
| `Parte 2/formador.php`, `acoes_formacoes.php` | Trainer page and grades |
| `Parte 2/admin.php`, `acoes_admin.php` | Administrative page and actions |

## Security review

This project was made to learn databases, and it should only run on a local computer. These are its main security problems and how they can be solved:

| Problem | Risk | Solution |
| :--- | :--- | :--- |
| Values from forms are placed directly in SQL queries | SQL injection | Prepared statements |
| Passwords are saved as plain text | Anyone who reads the database gets them | `password_hash` and `password_verify` |
| The administrative pages do not check the session | They can be opened without a login | Check the user and their role on every page |
| The application connects as `root` | A single flaw gives access to everything | A database user with only the necessary permissions |

## Known limitations

- Creating an internship on the page fails if MySQL is in strict mode, because some grades have no default value. The default settings of XAMPP do not use this mode.
- When a student has more than one internship, a new grade is applied to all of them.
- The list of companies only shows those with places registered for the current year.

## What this project taught

- How to design a relational database from a UML model.
- How to use keys, triggers, procedures and views to protect and organise data.
- How to connect a web application to a database.
- Why security must be part of the design from the beginning.
