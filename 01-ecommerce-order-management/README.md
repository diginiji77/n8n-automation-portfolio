# E-commerce Order Management Automation

An end-to-end e-commerce order management system built with **n8n**, **PostgreSQL**, **Google Sheets**, **Slack**, and **SMTP**.

This project automates the order-processing lifecycle, from initial order submission and inventory validation to fulfillment tracking, customer confirmation, and error notifications.

## Workflows

The project consists of four connected workflows:

| Workflow | Description |
|---|---|
| 01 — Database Setup | Creates the PostgreSQL tables, imports initial inventory, and verifies the database. |
| 02 — E-commerce Order Management | Receives orders, validates customer and product information, checks inventory, detects duplicates, and routes valid orders for processing. |
| 03 — Order Processing | Deducts inventory atomically, records order items, tracks fulfillment, updates order status, and sends customer confirmation emails. |
| 04 — Error Handling | Captures workflow failures and sends notifications through Slack and email. |

## Workflow Architecture

The automation is built around four interconnected n8n workflows. Together, they manage the order lifecycle, maintain inventory accuracy, track fulfillment, and handle operational failures.

### System Overview

```mermaid
flowchart TD
    A["Customer submits an order"] --> B["02 — E-commerce Order Management"]

    B --> C["Validate customer information"]
    C --> D["Validate product data"]
    D --> E["Check for duplicate orders"]
    E --> F["Check product availability"]

    F --> G{"Order valid and stock available?"}

    G -->|No| H["Reject or flag order"]
    H --> I["Customer notification / Slack alert"]

    G -->|Yes| J["Save order in PostgreSQL"]
    J --> K["03 — Order Processing"]

    K --> L["Check existing order status"]
    L --> M["Deduct inventory atomically"]
    M --> N["Record individual order items"]
    N --> O["Register fulfillment"]
    O --> P["Update Google Sheets"]
    P --> Q["Mark order as processed"]
    Q --> R["Send customer confirmation email"]
    R --> S["Update confirmation status"]

    T["01 — Database Setup"] -.-> U["PostgreSQL Database"]
    U -.-> J
    U -.-> L
    U -.-> M
    U -.-> N
    U -.-> O
    U -.-> Q
    U -.-> S

    B -.-> V["04 — Error Handling"]
    K -.-> V
    V --> W["Slack error notification"]
    V --> X["Email error notification"]
```

### Workflow Responsibilities

| Workflow | Responsibility |
|---|---|
| **01 — Database Setup** | Creates the PostgreSQL tables, defines database constraints and indexes, imports initial inventory, and verifies the database. |
| **02 — E-commerce Order Management** | Receives incoming orders, validates customer and product information, detects duplicate orders, checks inventory availability, and forwards valid orders for processing. |
| **03 — Order Processing** | Performs atomic inventory deduction, records individual order items, tracks fulfillment in PostgreSQL and Google Sheets, updates order status, and sends customer confirmation emails. |
| **04 — Error Handling** | Captures workflow execution failures and sends operational notifications through Slack and email. |

### External Services

- **PostgreSQL:** Stores orders, inventory, order items, and fulfillment records.
- **Google Sheets:** Provides a fulfillment tracking record.
- **Slack:** Delivers operational notifications and error alerts.
- **SMTP:** Sends customer confirmations and error notification emails.

The workflows use database-level safeguards, including atomic inventory updates and duplicate protection, to improve reliability and prevent repeated processing from unintentionally deducting stock more than once.

## Workflow Screenshots

### 1. Database Setup
![Database Setup](screenshots/01-database-setup.png)

### 2. Order Management
![Order Management](screenshots/02-order-management.png)

### 3. Order Processing — Part 1
![Order Processing - Part 1](screenshots/03-order-processing-1.png)

### 4. Order Processing — Part 2
![Order Processing - Part 2](screenshots/03-order-processing-2.png)

### 5. Error Handling
![Error Handling](screenshots/04-error-handling.png)

## Key Features

- Automated order intake and validation
- Duplicate order detection
- Real-time inventory availability checks
- Atomic inventory deduction using PostgreSQL
- Protection against repeated inventory deductions
- Individual order-item recording
- Fulfillment tracking with Google Sheets
- Automated customer confirmation emails
- Slack and email error notifications
- Centralized PostgreSQL order and inventory records

## Technology Stack

- **n8n** — Workflow automation and orchestration
- **PostgreSQL** — Database and inventory management
- **Google Sheets** — Fulfillment tracking
- **Slack** — Operational notifications
- **SMTP** — Customer emails and error notifications
- **JavaScript** — Custom validation and data processing
- **SQL** — Database operations and transaction-safe inventory updates

## Project Structure

```text
01-ecommerce-order-management/
│
├── workflows/
│   ├── 01-database-setup.json
│   ├── 02-order-management.json
│   ├── 03-order-processing.json
│   └── 04-error-handling.json
│
├── screenshots/
│   ├── 01-database-setup.png
│   ├── 02-order-management.png
│   ├── 03-order-processing-1.png
│   ├── 03-order-processing-2.png
│   └── 04-error-handling.png
│
└── README.md
```

## Setup

1. Install or access an n8n instance.
2. Set up a PostgreSQL database.
3. Import and execute the Database Setup workflow.
4. Import the remaining workflows.
5. Configure your own PostgreSQL, Google Sheets, Slack, and SMTP credentials.
6. Connect the workflows as described above.
7. Publish the workflows that need to run automatically.

**Note:** Workflow exports are provided without personal credentials. You must configure your own integrations before running them.

## Testing

The workflows were tested using sample e-commerce orders.

Testing covered:
- Successful order processing
- Inventory deduction
- Order-item recording
- Fulfillment status updates
- Customer email confirmation
- Error notifications
- Duplicate-protection behavior

## Project Status

Completed — portfolio version.

---

Built as an automation engineering portfolio project.
