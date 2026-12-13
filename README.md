# Property Rental System (OOAD)

A desktop property rental management system in **Java Swing**, built for **TSE2101 Object-Oriented Analysis and Design** at Multimedia University.

## Roles

- **Admin:** approve new registrations, manage users and see every property
- **Owner / Agent:** add, edit, hide, activate or delete their properties
- **Tenant:** browse properties and filter by type (apartment, condominium, service residence) or facilities (Wi-Fi, swimming pool)

## Design

MVC-style split into models (`Property`, `User`, `Owner`, `Tenant` ...), views (`*View.java`, `*Frame.java`) and a `PropertyController`. Data is kept in plain text files (`UserList.txt`, `PropertyList.txt`).

The class diagram and the full report are in [`REPORT/`](REPORT).

## Run

```bash
javac *.java
java LoginFrame
```
