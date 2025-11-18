# System Design Documentation

This page contains all technical design artifacts for the Smart Scheduling System.

## 1. ERD (Entity-Relationship Diagram)
```text
+----------------+        1         *      +----------------+
|    Employee    |-------------------------|     Schedule   |
+----------------+                         +----------------+
| EmployeeID PK  |                         | ShiftID PK     |
| Name           |                         | EmployeeID FK  |
| Role           |                         | Date           |
| Availability   |                         | StartTime      |
| Phone          |                         | EndTime        |
| TrainingStatus |                         | Status         |
+----------------+                         +----------------+
        | 1                                             ^
        |                                               |
        | *                                             | *
+----------------+                         +----------------+
|   Training     |                         | Notifications |
+----------------+                         +----------------+
| TrainingID PK  |                         | NotifyID PK    |
| EmployeeID FK  |                         | EmployeeID FK  |
| ModuleName     |                         | Message        |
| Status         |                         | Timestamp      |
+----------------+                         +----------------+

+----------------+        1         *      +----------------+
|    Vendor      |-------------------------|    Inventory   |
+----------------+                         +----------------+
| VendorID PK    |                         | ItemID PK      |
| VendorName     |                         | VendorID FK    |
| ContactInfo    |                         | ItemName       |
| Reliability    |                         | Quantity       |
+----------------+                         | ReorderPoint   |
                                          | WasteAmount    |
                                          +----------------+

+----------------+        1         *      +----------------+
|    Business    |-------------------------|    Forecast    |
+----------------+                         +----------------+
| BusinessID PK  |                         | ForecastID PK  |
| Name           |                         | BusinessID FK  |
| Type           |                         | ForecastType   |
| Location       |                         | InputData      |
+----------------+                         | OutputData     |
                                          +----------------+
```


## 2. Data Flow Diagram (DFD)
```text
                +---------------------------+
                |        Employees          |
                +---------------------------+
                            |
                            | Availability, Requests
                            v
                      +-----------+
                      | Scheduling|
                      |  Service  |
                      +-----------+
                            |
                            | Published Schedule
                            v
                    +------------------+
                    | Notifications    |
                    | & Messaging      |
                    +------------------+
                            ^
                            |
                            | Alerts, Updates
                            |
+----------------+       +----------+      +----------------+
| Inventory      |<----->|  API     |<---->|   Manager      |
| Service        |       | Gateway  |      |   Dashboard    |
+----------------+       +----------+      +----------------+
       ^                        ^
       |                        |
       | Vendor Data            | Forecast Input
       |                        |
+----------------+        +------------+
| Vendor System  |        | Analytics  |
| Deliveries     |        | Engine     |
+----------------+        +------------+
                                |
                                | Predictions
                                v
                         +--------------+
                         | Forecasting  |
                         |     AI       |
                         +--------------+
```


## 3. System Architecture Diagram
```text
                        +----------------------+
                        |      Frontend        |
                        |  (Web / Mobile App)  |
                        +----------+-----------+
                                   |
                                   | HTTP Requests
                                   v
                           +---------------+
                           |  API Gateway  |
                           +------+--------+
                                  |
     +----------------------------+----------------------------+
     |                            |                            |
     v                            v                            v
+------------+             +--------------+             +---------------+
| Scheduling |             | Inventory    |             | Notification  |
|  Service   |             |   Service    |             |   Service     |
+------------+             +--------------+             +---------------+
     |                            |                            |
     | Schedule Data              | Inventory Data             | Alerts
     |                            |                            |
     +----------------------------+----------------------------+
                                   |
                                   v
                         +-----------------------+
                         |   Central Database    |
                         |  (PostgreSQL / SQL)   |
                         +------------+----------+
                                      |
                                      | ETL
                                      v
                           +----------------------+
                           |   Analytics Engine   |
                           +----------+-----------+
                                      |
                                      | Input Data
                                      v
                               +-----------------+
                               | Forecasting AI  |
                               +-----------------+
```


## 4. User Interface Wireframes
- Login Screen  
- Manager Dashboard  
- Employee Dashboard  
- Schedule View  
- Inventory View  
*(Insert Figma links or screenshots)*

## 5. Use Case Diagrams
*(Optional but looks very professional)*



erDiagram
    BUSINESS {
      int BusinessID PK
      string Name
      string Type
      string Location
    }
    EMPLOYEE {
      int EmployeeID PK
      string Name
      string Role
      string Phone
      string Availability
      string TrainingStatus
    }
    SCHEDULE {
      int ShiftID PK
      int EmployeeID FK
      date Date
      time StartTime
      time EndTime
      string Status
    }
    TRAINING {
      int TrainingID PK
      int EmployeeID FK
      string ModuleName
      string Status
    }
    NOTIFICATION {
      int NotifyID PK
      int EmployeeID FK
      string Message
      datetime Timestamp
    }
    VENDOR {
      int VendorID PK
      string VendorName
      string ContactInfo
      float ReliabilityScore
    }
    INVENTORY {
      int ItemID PK
      int VendorID FK
      string ItemName
      int Quantity
      int ReorderPoint
      int WasteAmount
    }
    FORECAST {
      int ForecastID PK
      int BusinessID FK
      string ForecastType
      string InputData
      string OutputData
    }

    BUSINESS ||--o{ EMPLOYEE : employs
    EMPLOYEE ||--o{ SCHEDULE : "has"
    EMPLOYEE ||--o{ TRAINING : "completes"
    EMPLOYEE ||--o{ NOTIFICATION : "receives"
    VENDOR ||--o{ INVENTORY : supplies
    BUSINESS ||--o{ FORECAST : "requests"
    INVENTORY ||--o{ FORECAST : "feeds"
