# Logistic-On-Rails — Railway Logistics Management System

Integrator project of the **3rd semester** of the Informatics Engineering degree at ISEP (group 092, October 2025 – January 2026). A team of 5 delivered the system in **3 Scrum sprints**, combining algorithms and data structures, databases, computer architecture and software engineering.

<!-- TODO: add a screenshot of the JavaFX interface and/or the console menu here, e.g. ![GUI](docs/images/gui.png) -->

## What it does

- **Railway network and freight logistics**: stations, warehouses, routes, trains and freight management.
- **Route planning and scheduling**: route and path calculation, travel-time and speed computation, train assembly, dispatching and schedule visualization.
- **Graph algorithms**: minimal backbone of the network and centrality analysis.
- **Geographic search** over stations using a **k-d tree**.
- **Data import** from the provided datasets.
- **Two interfaces**: console menus and a **JavaFX** application.
- **Oracle database** with the schema and SQL scripts developed for the databases course.
- **Low-level routines in RISC-V assembly**, called from C and tested with the Unity framework.

## Tech stack

| Area | Technologies |
|---|---|
| Application | Java 17, Maven, JavaFX |
| Database | Oracle Database (SQL and PL/SQL), JDBC |
| Low level | C, RISC-V assembly, Makefiles, Unity (C testing) |
| Quality | JUnit, test-driven development |
| Process | Scrum (3 sprints, sprint reports and burndown in `Scrum/`) |
| Tools | Git, Graphviz export of the network |

## Repository structure

```
src/                      Java application (package LAPR3: UI menus, JavaFX UI, services)
stationMngt/ARQCP/        C and RISC-V assembly (computer architecture), with Makefiles and tests
warehouseMngt/            Warehouse management module
definitive-structure/     System documentation, including the database user stories (BDDAD)
Dataset/                  Datasets used by the application
Scrum/                    Sprint planning, reviews and reports (sprint1 to sprint3)
```

## Getting started

**Prerequisites:** JDK 17 and Maven. For the database-backed features you also need an Oracle database (the default JDBC URL in `src/main/resources/application.properties` points to an ISEP server that is not reachable from outside the university).

```bash
mvn clean package            # compile and run the unit tests
mvn javafx:run               # start the JavaFX application
```

The console version starts from the `LAPR3.Application` main class (run it from your IDE or from the packaged jar).

For the C and assembly part, see the `Makefile` inside each `stationMngt/ARQCP/...` folder.

## My contribution

I worked as **rotating Scrum Master and developer** in a team of 5. My main work:

- **Route planning and train assembly** services and the related console menus (data import, freight management).
- A **graph algorithm user story** (minimal backbone of the network).
- **RISC-V assembly routines** for the computer architecture sprints: median, data extraction, decryption and command formatting.
- **SQL scripts** for the Oracle database.
- **Unit tests** with JUnit, following TDD.