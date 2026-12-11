# Student Management System – PostgreSQL

A beginner-friendly SQL database project for managing students, courses, enrollments and academic results. It uses fictional sample records and does not require a frontend.

## Technologies
- PostgreSQL
- SQL and PL/pgSQL
- pgAdmin 4 (or psql)

## Database design

```text
students (1) ---- (many) enrollments (many) ---- (1) courses
```

- `students`: student ID, name, email, department and admission year.
- `courses`: course ID, course name and credits.
- `enrollments`: student ID, course ID, enrollment date and marks. The composite primary key prevents duplicate enrollment in a course.

## Features
- Create and populate relational tables using primary keys, foreign keys and constraints.
- Demonstrate INSERT, SELECT, UPDATE and DELETE.
- Generate student results and course-level reports with joins, aggregates and subqueries.
- Rank students using DENSE_RANK and handle pending results with NULL and CASE.
- Reuse a results view and a PL/pgSQL average-marks function.
- Demonstrate a transaction with ROLLBACK and a course lookup index.

## How to run
1. Open pgAdmin and connect to your local PostgreSQL server.
2. Right-click Databases, select Create > Database and create `student_db`.
3. Open the Query Tool for `student_db`.
4. Open `student_management.sql` and execute the entire script once. It creates a new schema named `student_management`. Use a fresh database if you want to rerun the entire setup.
5. Select each reporting query individually and execute it to see its output. If using a new Query Tool tab, first run `SET search_path TO student_management, public;`.
6. Try changing the filters, writing your own queries, and checking the results.

## Expected checks (calculated from the sample data)
| Check | Expected result |
|---|---|
| Students | 6 |
| Courses | 4 |
| Enrollments | 12 |
| Average marks for student 1 | 87.00 |
| Student without enrollment | Diya Jain |
| Pending results | 1 |
| Failed results (pass threshold 40) | 1 |

## Learning objectives
Understand how to design a relational database, retrieve meaningful information, enforce data integrity and safely modify records.

## Verification status
This is a generated starter project. The expected results are calculated from the seed data; it has not been executed against a live PostgreSQL server here. Run it locally, verify the output, and make your own changes before presenting it as hands-on work.
