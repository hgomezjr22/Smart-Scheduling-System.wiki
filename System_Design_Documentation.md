# 🟦 System Design Documentation

This page contains all technical design artifacts for the Smart Scheduling System.

**Note: These diagrams represent the full conceptual architecture of a future coded version. The current semester’s MVP is implemented in Bubble.io and focuses on core scheduling, availability, and confirmation workflows.**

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


## 5. Use Case Diagrams
LEGEND:
 - Manager → UC1–UC5
 - Employee → UC6–UC8
 - UC4 triggers UC5 (alerts)
 - UC5 notifies both Manager and Employee

```text
Manager
 +----------------+ 
 | Create Schedule| ----+
 +----------------+     |
                        v
 +----------------+   +----------------+
 | Assign Shifts  |-->| Send Alerts    |
 +----------------+   +----------------+
        ^
        |
Employee
 +----------------+
 | View Schedule  |
 +----------------+
        |
        v
 +----------------+
 | Request Swap   |
 +----------------+




