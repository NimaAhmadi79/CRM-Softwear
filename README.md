# CRM Software

A desktop **CRM / warehouse-management** application written in **Java** with a
**JavaFX** graphical interface. It models companies, their managers, employees and
products, so a small business can keep track of its warehouse, staff and the items it
buys and sells to customers.

## Features

- Manage **companies** (name, address, phone) and assign a **manager** to each.
- Add, remove and edit **products** (name, company, production/expiry dates, code).
- Add and remove **employees** and **managers**.
- Object-oriented design with a `Person` base class specialised into `Employee` and
  `Manager`.
- Simple persistence — company/product/employee data is saved and reloaded between runs.
- JavaFX front end (`Graphic.java`) for interacting with the system.

## Domain model

| Class | Responsibility |
| --- | --- |
| `Company` | Holds a company's details, its manager, employees and products; save/load. |
| `Person` | Base class for people in the system. |
| `Employee` / `Manager` | Specialised people (inherit from `Person`). |
| `Product` | A stock item (name, owning company, dates, code). |
| `Graphic` | JavaFX user interface. |
| `Main` | Entry point and the add/remove/edit operations. |

## Tech stack

- **Language:** Java
- **UI:** JavaFX
- **Structure:** standard `src/` layout with a `module-info.java` (Java Platform Module System)

## Project structure

```
CRM-Softwear/
└── src/
    ├── module-info.java
    └── nima/
        ├── Main.java        # entry point + CRUD operations
        ├── Company.java
        ├── Person.java
        ├── Employee.java
        ├── Manager.java
        ├── Product.java
        ├── Myfile.java      # file persistence helper
        └── Graphic.java     # JavaFX UI
```

## Build & run

Requires a **JDK (11+)** and the **JavaFX SDK** on the module path.

With the JavaFX SDK available, from the `src/` directory:

```bash
# compile
javac --module-path /path/to/javafx-sdk/lib --add-modules javafx.controls,javafx.graphics \
      module-info.java nima/*.java -d out

# run
java  --module-path "/path/to/javafx-sdk/lib:out" -m <module-name>/nima.Main
```

Opening the project in an IDE such as **IntelliJ IDEA** or **Eclipse** (with JavaFX
configured) is the simplest way to build and run it.

## Status

An object-oriented Java/JavaFX learning project. IDE files (`.idea/`, `*.iml`) and build
output (`out/`) are not tracked.
