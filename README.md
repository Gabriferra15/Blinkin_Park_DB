# Blinkin' Park — Parking Management Database

Database project for **Laboratorio di Basi di Dati** (A.A. 2025/2026), **Università degli Studi di Torino**.  
Conceptual, logical, and physical database design for **Blinkin' Park**, a Turin-based parking operator managing indoor garages, street parking zones, annual passes, staff shifts, anomalies, and fines.

## 👤 Author
- **Gabriele Ferrante** — Computer Science Student @ Università degli Studi di Torino

## 📖 Overview
The system models parking operations across two main modalities:
- **Hourly single tickets** priced by city zone (`Zona`).
- **Nominal annual passes** (`Abbonamento`) allowing a registered user to park any owned vehicle (`Veicolo`), one at a time.

It also covers customer ratings (`Valutazione`), promotional discounts (`Sconto`), garage operators and managers (`Operatore`, `Responsabile`), rotating street inspectors (`Controllore`), work shifts (`Turno`), anomalies (`Anomalia`), and sanctions (`Sanzione`).

## 🗂️ Repository Files
- `Parking_Project_DB.pdf` — Full 30-slide deck (requirements, glossary, E-R diagrams, business rules `BR1`–`BR5`, volume tables, redundancy analysis, logical schema, SQL DDL/DML, and integrity tests).
- `Parking_Project_DB.pptx` — Editable presentation source.

## 🛠️ Key Design & Engineering Highlights
- **Conceptual & Logical Restructuring:** Merged generalizations (`Personale`, `Parcheggio`) with explicit business rules and introduced surrogate keys (`ID_Abbonamento`, `ID_Sosta`, `ID_Anomalia`, `ID_Sanzione`) while preserving natural/composite `UNIQUE` constraints.
- **Redundancy Trade-Off Analysis:** Evaluated storing `DisponibilitaPosti` on `Parcheggio` versus computing active stays on the fly, trading negligible storage overhead for a major reduction in daily read accesses.
- **Integrity Verification:** Documented `DELETE`/`UPDATE` test cases covering foreign-key restrictions, optional ownership detachment, and safe removals.

## ⚠️ Notes & Known Limitations
- Extracted from course presentation slides (`AUTO_INCREMENT` / `DATETIME` style DDL).
- Minor naming/constraint inconsistencies present in the original deck (e.g., `CapienzaCat` vs. `CapienzaCategoria`, `Statovalidita` vs. `StatoValidita`, and `UNIQUE` handling on `Responsabile` for nullable entries) should be reviewed before adapting the scripts to a production DBMS.
