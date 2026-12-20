# Automated Appointment Booking System

An automated appointment booking solution built with n8n. The system checks Google Calendar availability, confirms appointments, and offers alternative time slots when the requested time is unavailable.

## Project Overview

This project consists of two interconnected workflows:

- **WF1 – Automated Appointment Booking:** Receives appointment requests, validates customer information, checks calendar availability, books available appointments, and generates alternative slots when necessary.
- **WF2 – Alternative Appointment Selection:** Allows customers to select an alternative appointment, checks availability again, confirms successful bookings, and generates new alternatives if a selected slot is no longer available.

## Workflow Architecture

```mermaid
flowchart TD
    A[Customer Submits Appointment Request] --> B[WF1: Automated Appointment Booking]
    B --> C{Requested Slot Available?}
    C -->|Yes| D[Create Calendar Event]
    D --> E[Send Confirmation]
    C -->|No| F[Generate Alternative Slots]
    F --> G[Email Alternatives to Customer]
    G --> H[Customer Selects a Slot]
    H --> I[WF2: Alternative Appointment Selection]
    I --> J{Selected Slot Available?}
    J -->|Yes| K[Confirm Booking]
    K --> L[Send Confirmation and Notify Team]
    J -->|No| M[Generate New Alternatives]
    M --> G
```

## Key Features

- Automated appointment request handling.
- Google Calendar availability checks.
- Automatic appointment creation.
- Alternative time-slot generation.
- Customer selection through email links.
- Rechecking availability before confirming selected alternatives.
- Automatic generation of new alternatives if a selected slot becomes unavailable.
- Customer email notifications.
- Slack team notifications.
- Google Sheets booking and alternative-slot tracking.
- Timezone-aware appointment scheduling.

## Technologies Used

- n8n
- Google Calendar API
- Google Sheets
- JavaScript
- Luxon DateTime
- SMTP Email
- Slack

## Project Structure

```text
02-automated-appointment-booking/
├── README.md
├── screenshots/
└── workflows/
    ├── 01-automated-appointment-booking.json
    └── 02-alternative-appointment-selection.json
```

## Setup

1. Import both workflow JSON files into n8n.
2. Configure Google Calendar credentials.
3. Configure Google Sheets credentials and select the appropriate spreadsheet.
4. Configure SMTP email credentials.
5. Configure Slack credentials.
6. Replace placeholder IDs with your own Google Calendar and Google Sheets IDs.
7. Configure the public webhook URL for external customer access.
8. Test both workflows before publishing.

**Note:** Workflow exports are provided without credentials or private account identifiers. Credentials must be configured separately after importing.

## Testing

The main booking and alternative-selection paths were tested, including:

- Successful appointment booking.
- Handling unavailable requested time slots.
- Generating and emailing alternative appointments.
- Successfully booking a customer-selected alternative.
- Detecting when a previously offered alternative becomes unavailable.
- Generating and emailing fresh alternatives.

## Project Status

Completed and tested.
