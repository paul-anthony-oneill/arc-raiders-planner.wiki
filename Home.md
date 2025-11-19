# Welcome to the ARC Raiders Loot Planner Wiki

The **ARC Raiders Planner** is a sophisticated companion tool designed for the 2025 extraction shooter *ARC Raiders*. It bridges the gap between raw game data and actual player strategy, combining automated data ingestion with custom visualization tools.

## Project Mission

I've been obsessed with ARC Raiders since it released, but something I always have trouble with is deciding what to do, what items I need to find, what map should I go to, which areas should I go to when I deploy to find what I need, what is the optimal path to maximise my chances of finding that item or destroying a specific enemy.

ARC Raiders has areas of each map categorised by **Loot Type**, for example, the _Control Tower_ on the Dam Battlegrounds map is marked as containing `Security` and `Technological` items. I.e. the loot pool for those areas have higher chances for spawning those types of items.

By aggregating data from external community APIs and mapping it to a normalized internal database, the Planner provides players with data-driven recommendations on where to deploy, what loot density to expect, and exactly where to look on a visual map.

## Key Features

### Intelligent Loot Planning
Instead of manually checking wikis and in-game maps, users simply search for an item. The system analyzes the item's **Loot Type** (e.g., Industrial, Mechanical) and queries the database to rank every game map based on the concentration of relevant loot zones.

### Dynamic Visual Mapping
A fully interactive map built with **React Leaflet** allows users to visualize recommended zones.
* **Smart Layers:** Toggles between "Loot Zones" (Polygons) and specific "Markers" (Enemy spawns, crates).
* **Custom Coordinate System:** Utilizes a bespoke linear transformation engine to map external POI marker coordinates onto a standardized web-map projection.

### Automated Data Pipeline (ETL)
The backend features a robust synchronization engine that pulls thousands of items and markers from the **Metaforge API**.
* **Self-Healing:** The system can be updated via a secured API endpoint.
* **Data Integrity:** Raw data is stored alongside local calibration metadata, ensuring that map alignment fixes are non-destructive.

### Built-in Level Editor
To manage the spatial data, the application includes a custom-built **Map Editor**. This internal tool allows administrators to:
* Draw and define loot zones visually.
* Calibrate coordinate systems using a 4-point linear transformation algorithm.
* Generate production-ready SQL migration scripts directly from the UI.

---

## Technical Stack

This project demonstrates a production-ready **3-Tier Architecture**:

* **Frontend:** React (TypeScript, Vite), Leaflet.js
* **Backend:** Java 21, Spring Boot 3.5.7
* **Database:** PostgreSQL 15 (Managed via Docker & Flyway)
* **DevOps:** TO-DO: GitHub Actions for automated data synchronization

---

## Documentation Index

* **[Custom Map Editor](https://github.com/paul-anthony-oneill/arc-raiders-planner/wiki/Custom-Map-Editor-&-Zone-Management):** How I tackled creating map zones as visual polygons.
* **[Coordinate Calibration Tool](https://github.com/paul-anthony-oneill/arc-raiders-planner/wiki/Coordinate-Calibration-Tool):** How I solved the coordinate mismatch problem.
* **[Setup Guide](link-to-setup-page):** Instructions for running the app locally with Docker.
