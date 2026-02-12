# 🏨 Hotel Management Database System

A full-stack hotel management system built with **SQL Server (T-SQL)** for the backend database and **Python (Streamlit)** for the interactive UI, with **Tableau** connected for live data visualization and analytics.

## 📌 Project Overview

This system manages end-to-end hotel operations including guest management, room bookings, check-in/check-out workflows, billing with tax and discount calculations, staff scheduling, maintenance tracking, and analytics reporting.

## 🏗️ Architecture

```
Hotel Management System
├── SQL Server Database (20+ normalized tables)
├── T-SQL Backend (Stored Procedures, Triggers, Views, Functions)
├── Python Streamlit UI (12 interactive modules)
└── Tableau Dashboards (Live data visualization)
```

## 🗄️ Database Design

### Tables (20+)
| Category | Tables |
|----------|--------|
| **Guest & Booking** | GUEST, BOOKING, ROOM, ROOM_BOOKING_ASSIGNMENT |
| **Billing & Payments** | INVOICE, INVOICE_TAX, TAX, PAYMENT, DISCOUNT, BOOKING_DISCOUNT |
| **Services** | SERVICE, SERVICE_TRANSACTION, RESTAURANT_ORDER, ORDER |
| **Staff & Operations** | STAFF, SHIFT, TASK, TASK_ASSIGNMENT, ROOM_ASSIGNMENT |
| **Maintenance** | MAINTENANCE_REQUEST |
| **Audit** | BOOKING_AUDIT |

### Stored Procedures
- `sp_CheckInGuest` – Processes guest check-in with invoice generation and room status update
- `sp_CheckOutGuest` – Handles checkout with final bill calculation, tax computation, and payment processing
- `sp_FindAvailableRooms` – Searches available rooms by date range, type, and capacity
- `sp_MakeReservation` – Creates bookings with room availability validation
- `sp_ProcessMonthlyBilling` – Generates monthly billing summaries

### Views
- `vw_RevenueReport` – Monthly revenue breakdown by payment type
- `vw_RoomBookingStatus` – Real-time room and booking status
- `vw_GuestHistory` – Guest stay history with total spend and ratings
- `vw_DailyOperations` – Today's check-ins and check-outs

### Triggers
- `trg_BookingAudit` – Logs all INSERT, UPDATE, DELETE operations on bookings
- `trg_ValidatePayment` – Validates payment amount matches invoice total before processing
- `trg_UpdateRoomStatus` – Automatically updates room status based on maintenance priority
- `trg_AutoEncryptGuest` – Encrypts guest PII on INSERT/UPDATE

### User-Defined Functions
- `fn_CalculateTotalBill` – Computes total bill with room charges, services, discounts, and 9% tax
- `fn_IsRoomAvailable` – Checks room availability for a date range
- `fn_GetStayDuration` – Returns number of nights for a booking
- `fn_GetOccupancyRate` – Calculates hotel occupancy percentage
- `fn_DecryptData` – Decrypts AES-256 encrypted guest data

### Security
- **AES-256 column-level encryption** for guest PII (phone, email, address)
- Symmetric key encryption with certificate-based key management
- Auto-encryption trigger on guest data insert/update

### Performance Optimization
- Composite non-clustered indexes on high-traffic tables
- Covering indexes with INCLUDE columns for query optimization

## 💻 Streamlit UI

Interactive web interface with **12 modules**:

| Module | Features |
|--------|----------|
| **Dashboard** | KPI metrics, recent bookings overview |
| **Guests** | Full CRUD operations with search |
| **Rooms** | Room management with type/status filtering |
| **Bookings** | Create, check-in, check-out, cancel with stored procedure integration |
| **Services** | Service catalog management and booking assignment |
| **Staff** | Staff management and shift scheduling |
| **Tasks** | Task creation, assignment, and status tracking |
| **Maintenance** | Request management with priority-based ordering |
| **Discounts** | Discount management and booking application |
| **Payments** | Payment tracking and billing summaries |
| **Feedback** | Guest rating and comment collection |
| **Reports** | 7 analytical reports (Revenue, Occupancy, Staff Performance, Audit Trail, etc.) |

## 📊 Data Visualization (Tableau)

Connected Tableau to the live SQL Server database for interactive dashboards:
- Revenue trend analysis
- Room occupancy analytics
- Guest segmentation and insights

## 🛠️ Tech Stack

- **Database:** Microsoft SQL Server, T-SQL
- **Backend Logic:** Stored Procedures, Triggers, Views, UDFs
- **Security:** AES-256 Encryption, Symmetric Keys, Certificates
- **UI:** Python, Streamlit, Pandas
- **Data Visualization:** Tableau (live connection)
- **Connectivity:** PyODBC

## 📂 Project Structure

```
HotelManagementDB/
├── database/
│   ├── 01_create_tables.sql          # Database schema (20+ tables)
│   ├── 02_insert_data.sql            # Sample data
│   ├── 03_encryption_setup.sql       # AES-256 encryption infrastructure
│   ├── 04_indexes.sql                # Performance optimization indexes
│   └── 05_stored_procedures_views_triggers.sql  # All PSM objects
├── ui/
│   ├── app.py                        # Streamlit application (12 modules)
│   └── database.py                   # Database connection layer
├── requirements.txt
└── README.md
```

## 🚀 Setup & Installation

### Prerequisites
- Microsoft SQL Server (2019+)
- Python 3.8+
- ODBC Driver 18 for SQL Server
- Tableau Desktop (for visualization)

### Database Setup
Run the SQL scripts in order:
```bash
# 1. Create database and tables
sqlcmd -S localhost -i database/01_create_tables.sql

# 2. Insert sample data
sqlcmd -S localhost -i database/02_insert_data.sql

# 3. Set up encryption
sqlcmd -S localhost -i database/03_encryption_setup.sql

# 4. Create indexes
sqlcmd -S localhost -i database/04_indexes.sql

# 5. Create stored procedures, views, triggers, and functions
sqlcmd -S localhost -i database/05_stored_procedures_views_triggers.sql
```

### UI Setup
```bash
# Install dependencies
pip install -r requirements.txt

# Run the application
streamlit run ui/app.py
```

### Tableau Setup
1. Open Tableau Desktop
2. Connect to SQL Server → `localhost` → `HotelManagementDB`
3. Use the SQL views (`vw_RevenueReport`, `vw_RoomBookingStatus`, etc.) as data sources

## 📄 License

This project was developed as part of the Database Management course at Northeastern University.
