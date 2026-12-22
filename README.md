# DBMS-Practical-Riddhi-Deshmukh-11161

# DBMS Practical Assignment

**Name:** Riddhi Deshmukh  
**Roll Number:** RU-25-11161  
**Database:** PostgreSQL 16

## Attempted Practicals

- **Unit 1:** Q1.1 – University Database Blueprint, Q1.2 – Clinic Database Design
- **Unit 2:** Q2.1 – Campus Placement ER Model, Q2.2 – Keys and Integrity Constraints
- **Unit 3:** Q3.1 – Academic Records, Q3.2 – Retail Analytics
- **Unit 4:** Q4.1 – Functional Dependencies, Q4.2 – Normalization
- **Unit 5:** Q5.1 – PL/pgSQL Toolkit, Q5.2 – Audit Triggers

## How to Run

Make sure PostgreSQL 16 is installed and configured.

**Step 1: Create the database**

```bash
createdb -U postgres dbms_practical
```

**Step 2: Execute an SQL file**

```bash
psql -U postgres -d dbms_practical -a -f Unit_1/Unit_1_Q1_1.sql
```

**Step 3: Run other practicals**

Use the same command and replace the SQL file path with the required practical file.

## Repository Structure

```text
DBMS-Practical-Riddhi-RU-25-11161/
│
├── README.md
├── Unit_1/
├── Unit_2/
├── Unit_3/
├── Unit_4/
└── Unit_5/
```

## Notes

- Each unit contains exactly two attempted practicals.
- SQL scripts are written for PostgreSQL 16.
- Output screenshots and execution results are available in the respective `outputs/` folders.
- Written explanations and answers are provided in `.md` files.
- Statements marked `EXPECTED` or `DENIED` intentionally produce errors to demonstrate database constraints and permissions.
