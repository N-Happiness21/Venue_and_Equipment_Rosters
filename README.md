
# Venue and Equipment Rosters - Questions 1 & 2

SQL Server scripts for questions:

- **Question 1** — Client / Venue / Booking management (ST10481997_DATA6222_ExamQ1)
- **Question 2** — Equipment / Warehouse / Availability management
Each question creates its own database, tables, sample data, and answers the required query tasks.

---

## Question 1 — Client, Venue & Booking

### Database

`Reservations`

### Tables

#### `CLIENT`

| Column | Type | Constraints |
|---|---|---|
| `ClientID` | `VARCHAR(6)` | Primary Key |
| `ClientFullName` | `VARCHAR(20)` | NOT NULL |
| `ClientContact` | `VARCHAR(15)` | NOT NULL |

#### `VENUE`

| Column | Type | Constraints |
|---|---|---|
| `VenueID` | `VARCHAR(5)` | Primary Key |
| `VenueName` | `VARCHAR(25)` | NOT NULL |
| `VenueAddress` | `VARCHAR(30)` | NOT NULL |

#### `BOOKING`

| Column | Type | Constraints |
|---|---|---|
| `BookingID` | `VARCHAR(6)` | Primary Key |
| `ClientID` | `VARCHAR(6)` | NOT NULL, FK → `CLIENT(ClientID)` |
| `VenueID` | `VARCHAR(5)` | NOT NULL, FK → `VENUE(VenueID)` |
| `EventStartDate` | `DATE` | NOT NULL |
| `EventEndDate` | `DATE` | NOT NULL |
| `NumberOfAttendees` | `INT` | NOT NULL |

### Relationships
Client(1) -< Booking(many) >- (1) Venue


### Sample Data

- **Clients (5):** Lindiwe Mokoena, Mark Peterson, Ayanda Dlamini, Sipho Khumalo, Rachel Adams
- **Venues (5):** Grand Hall (JHB), City Convention Centre (DBN), Riverside Pavilion (PTA), Coastal Conference Hall (Gqeberha), Mountain View Centre (CPT)
- **Bookings (7):** `B00001`–`B00007` with various dates and attendee counts

> **Note:** Two bookings (`B00007` and `B00005`) have an `EventEndDate` *before* their `EventStartDate`. Check whether that's intentional or a typo.

---

## Question 1 Solutions

1.1. — View: `LargeBOOKINGs` : Creates a view of bookings in 2026 with **100+ attendees**.
1.2. Returns client details, event details, and attendee count for a given VenueID

1.3. Lists every venue with `BOOKINGS EXIST` or `NO BOOKINGS EXIST`

1.4. Sums attendee per venue

1.5. Venues with no bookings

## Question 2

### Database
`Equipment_Availability`

## Overview

This question covers:

- Database and table creation
- Composite primary keys
- Foreign key relationships
- Sample data insertion
- `ALTER TABLE` to add a column with a default value
- `UPDATE` to modify a specific row
- `LEFT JOIN` to find unmatched records
- Aggregation with `SUM`, `GROUP BY`, and `ORDER BY`
- Subquery to find maximum values

---

## Database Schema

### Table: `EQUIPMENT`

Stores the equipment types available.

| Column | Type | Constraints |
|---|---|---|
| `EQUIPMENT_ID` | `VARCHAR(5)` | Primary Key |
| `EQUIPMENT_NAME` | `VARCHAR(40)` | NOT NULL |

### Table: `WAREHOUSE`

Stores warehouse details.

| Column | Type | Constraints |
|---|---|---|
| `WAREHOUSE_ID` | `VARCHAR(5)` | Primary Key |
| `WAREHOUSE_NAME` | `VARCHAR(20)` | NOT NULL |
| `ADDRESS` | `VARCHAR(40)` | NOT NULL |

### Table: `AVAILABILITY`

Links equipment to warehouses and stores stock quantities.

| Column | Type | Constraints |
|---|---|---|
| `EQUIPMENT_ID` | `VARCHAR(5)` | NOT NULL, FK → `EQUIPMENT(EQUIPMENT_ID)` |
| `WAREHOUSE_ID` | `VARCHAR(5)` | NOT NULL, FK → `WAREHOUSE(WAREHOUSE_ID)` |
| `QUANTITY` | `SMALLINT` | NOT NULL |
| `STOCK_ORDERED` | `SMALLINT` | NOT NULL, DEFAULT `0` (added in 2.3) |


- One **equipment** item can be stored in many **warehouses**
- One **warehouse** can hold many **equipment** items
- `AVAILABILITY` is the bridge table holding the quantity per equipment–warehouse pair

---

## Sample Data

### Equipment (5)

| EQUIPMENT_ID | EQUIPMENT_NAME |
|---|---|
| E001 | FOOTBALL NETS |
| E002 | TRAINING CONES |
| E003 | CRICKET BATS |
| E004 | TENNIS RACKETS |
| E005 | GYM MATS |

### Warehouses (5)

| WAREHOUSE_ID | WAREHOUSE_NAME | ADDRESS |
|---|---|---|
| W001 | CENTRAL SPORTS DEPOT | 15 LOOP STREET, CAPE TOWN |
| W002 | NORTHERN SUPPLIES | 88 CHURCH STREET, POLOKWANE |
| W003 | COASTAL STORAGE | 44 MARINE ROAD, DURBAN |
| W004 | INLAND HUB | 9 PARK AVENUE, BLOEMFONTEIN |
| W005 | EASTERN DEPOT | 61 OXFORD STREET, EAST LONDON |

### Availability (5)

| EQUIPMENT_ID | WAREHOUSE_ID | QUATITY |
|---|---|---|
| E002 | W001 | 20 |
| E002 | W004 | 12 |
| E003 | W005 | 7 |
| E004 | W003 | 9 |
| E004 | W001 | 14 |

---

## Solutions
2.1 — Create database and tables
2.2 Insert Sample data
2.3 Add STOCK_ORDERED column
2.4 Update stock ordered for E004 at W003
2.5 Equipment with no availability costs
2.6 Total available per equipment
2.7 Warehouses with the maximum stock of E002

