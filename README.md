# Shipment Management System (with JsonPowerDB)

A state-of-the-art, high-performance web form application designed to manage and track logistics shipments. Built with a premium, responsive glassmorphism UI, this application utilizes **JsonPowerDB (JPDB)** as a serverless database backend to execute real-time operations including record insertion, automatic checking of unique IDs, and record updating.

---

## Table of Contents
1. [Description](#description)
2. [Scope of Functionalities](#scope-of-functionalities)
3. [Benefits of using JsonPowerDB](#benefits-of-using-jsonpowerdb)
4. [Screenshots & Illustrations](#screenshots--illustrations)
5. [Examples of Use](#examples-of-use)
6. [Release History](#release-history)
7. [Project Status](#project-status)
8. [Sources & References](#sources--references)

---

## Description
This project implements the **Shipment Management Form** microtask using JsonPowerDB. The form stores shipment data in the `SHIPMENT-TABLE` relation under the `DELIVERY-DB` database. 

It handles logistics metadata with the following input fields:
*   **Shipment No.** (Primary Key)
*   **Description**
*   **Source** (Origin location)
*   **Destination** (Target location)
*   **Shipping Date**
*   **Expected Delivery Date**

The UI features a dynamic state machine that guides user workflow:
1.  **Form Load/Reset**: All fields and buttons except `Shipment No.` are disabled. The cursor is focused on `Shipment No.`
2.  **Verification**: When a user inputs a `Shipment No.` and tabs/clicks out:
    *   *If the ID does not exist*: Enable `[Save]` and `[Reset]`, activate the remaining fields, and move focus to the `Description` field.
    *   *If the ID exists*: Fetch and populate the saved details, disable the `Shipment No.` field, enable `[Update]` and `[Reset]`, and focus on `Description` to allow editing.
3.  **Validation**: Ensures that all inputs are filled, and checks that `Expected Delivery Date` is on or after the `Shipping Date`.
4.  **Database Operations**: Executes PUT (Insert) and UPDATE commands on JsonPowerDB's REST endpoints, followed by a form reset.

---

## Scope of Functionalities
*   **Dynamic State Machine**: Controls the enabled/disabled state of input fields and buttons depending on the lifecycle stage.
*   **Instant Verification**: Hooks into input blur/change/keypress events to check database status asynchronously using JPDB Index Retrieval Language (IRL) APIs.
*   **RDBMS / NoSQL Blend**: Executes NoSQL schema-free operations while maintaining traditional RDBMS validation constraints like unique primary key mapping.
*   **Toast Notifications**: Custom neon toast alerts replace default browser dialogs to present API responses and input validation warnings gracefully.

---

## Benefits of using JsonPowerDB
*   **Simplest Data Retrieval**: Returns data directly in JSON formats, making client-side parsing straightforward.
*   **High Performance**: Powered by **PowerIndeX**, a superfast, real-time indexing engine that minimizes search latency.
*   **Schema-Free Architecture**: Dynamic database mapping allows easy modifications to the document structure without downtime.
*   **True Serverless Integration**: Frontend code communicates directly with the DB API endpoints via AJax, removing the need for intermediary backend layers.
*   **Low Development Overhead**: Reduces coding requirements and shortens development cycles significantly.

---

## Screenshots & Illustrations

### 1. Shipment Entry Dashboard
The default entry interface showing a clean glassmorphism layout, modern indicators, and neon styling details.
![Dashboard](Assets/Screenshots/Index.PNG)

### 2. New Shipment Verification
Verification in action when a unique, non-existent `Shipment No.` is typed. Fields and buttons unlock for editing.
![Form State](Assets/Screenshots/Dashboard.PNG)

### 3. Database Explorer Visualizer
A preview of the stored JSON record metadata retrieved from the database manager.
![Stored Data](Assets/Screenshots/Data.png)

---

## Examples of Use

### 1. Index Retrieval (GET Request Payload)
Retrieving a shipment record by primary key `Shipment-No.`:
```json
{
    "token": "90933469|-31949245512991952|90904212",
    "cmd": "GET",
    "dbName": "DELIVERY-DB",
    "rel": "SHIPMENT-TABLE",
    "jsonStr": "{\"Shipment-No.\":\"SH-TEST-7789\"}"
}
```

### 2. Insertion (PUT Request Payload)
Creating a new shipment record in `SHIPMENT-TABLE`:
```json
{
    "token": "90933469|-31949245512991952|90904212",
    "cmd": "PUT",
    "dbName": "DELIVERY-DB",
    "rel": "SHIPMENT-TABLE",
    "jsonStr": {
        "Shipment-No.": "SH-TEST-7789",
        "Description": "High value electronics",
        "Source": "Bangalore",
        "Destination": "San Francisco",
        "Shipping-Date": "2026-08-08",
        "Expected-Delivery-Date": "2026-08-11"
    }
}
```

---

## Release History
*   **v1.0.0 (Initial Release)**:
    *   Cleaned obsolete CRUD code templates.
    *   Implemented full Shipment Management form functionality in a single index page.
    *   Designed responsive dark theme stylesheet [style.css](file:///c:/Users/Alpha/Downloads/login2Explore_task/JsonPowerDB/style.css).
    *   Integrated dynamic button triggers with JsonPowerDB `jpdb-commons.js` v0.0.4.

---

## Project Status
**Completed & Verified**: All operations including validation, save, auto-population on retrieval, update, and reset have been fully tested and confirmed as working.

---

## Sources & References
*   [JsonPowerDB Official Documentation](https://login2explore.com/jpdb/docs.html)
*   [Login2explore Training Portal](http://login2explore.com)
