# DVLD — Driving & Vehicle License Department System

A desktop management system built with **C#**, **Windows Forms**, and **SQL Server**, structured around a **3-tier architecture** to separate data access, business rules, and presentation concerns.

## Architecture Overview
- **Database Layer (SQL Server):** Relational schema, constraints, and queries supporting people, users, applications, tests, licenses, and detention workflows.
- **Data Access Layer (DAL):** Encapsulates database connectivity and CRUD operations.
- **Business Logic Layer (BLL):** Enforces domain rules, validation, and coordination between the UI and DAL.
- **Presentation Layer (Windows Forms):** Reusable `User Controls`, event-driven communication, and workflow screens.

## Core Modules
- **People & Users:** Person records, user accounts, authentication, and global session handling.
- **Applications & Licenses:** New/local/international license workflows, renewals, replacements, and application tracking.
- **Tests & Appointments:** Scheduling, retake handling, and test result recording.
- **Detain & Release:** License detention and release workflows.

## Tech Stack
- **Language:** C#
- **UI:** Windows Forms
- **Database:** Microsoft SQL Server (T-SQL)

## Status
- Database and Business Logic layers implemented.
- Presentation layer reviewed and analyzed for data flow, `User Controls`, and event-driven interaction.

## Learning Context
Built as part of a structured software engineering roadmap focused on modular design, separation of concerns, and end-to-end data flow before moving into APIs and full-stack web development.
## Database Schema
![DVLD Database Diagram](Database%20Digram.jpeg)
