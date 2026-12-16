# Relational Databases — Entity-Relationship Diagrams (Lab 4)

Entity-Relationship Diagrams (ERD) modeling entities, attributes, primary identifiers, and cardinalities across three domain scenarios.

## Repository Structure
- `diagrams/er-diagram-lab4.docx` — ERD models and modeling assumptions for Exercises 1–3
- `assets/` — Optional exported diagram images
- `README.md` — Project overview and structure

## Exercises Covered
1. **University & Courses:** Models courses (`CourseNo`, name, credits, schedule/room), lecturers, and student course attendance (`MatriculationNo`, name, surname).
2. **Book Publishing:** Models publishers (`Name`, mailing address, phone), books (`ISBN`, title, price, page count), and authors (`ID`, name, address) with `1:N` publishing and `M:N` authorship relationships.
3. **Banking System:** Models banks (`Code`, name, address), branches (`ID`), loans (`ID`, type, amount), accounts (`Number`, type, balance), and customers (`ID`, name, address, phone).

## Tools
- Word / Diagramming Tool (ERD)
