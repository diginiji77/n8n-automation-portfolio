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
