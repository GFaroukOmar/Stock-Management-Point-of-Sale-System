# Stock Management & Point-of-Sale System

# 🌐 [VISIT THE PROJECT PORTFOLIO WEBSITE](YOUR_PORTFOLIO_PROJECT_URL)

**Explore the full project, architecture, technical decisions, diagrams, and 1:30-minute demonstration video on my portfolio website.**

**GitHub Repository:** [Stock Management & Point-of-Sale System](https://github.com/GFaroukOmar/Stock-Management-Point-of-Sale-System)

---

## Overview

A commercial desktop stock management and Point-of-Sale (POS) application designed for real-world business operations.

Developed independently from requirements analysis and architecture design to implementation, deployment, and production maintenance. The application has been sold and is currently used in real shops.

## Screenshots

### Point of Sale
![POS Screenshot](screenshots/pos.png)

### Inventory Management
![Inventory Screenshot](screenshots/inventory.png)

### Business Intelligence Dashboard
![Analytics Screenshot](screenshots/analytics.png)

## Technical Stack

- **Desktop:** Electron
- **Frontend:** React, TypeScript
- **Backend:** Node.js, Express
- **Database:** SQLite, TypeORM
- **Security:** bcrypt, RSA digital signatures
- **Architecture:** MVC, client-server, service layer
- **Communication:** Electron IPC, preload APIs, web services

## Technical Highlights

- Secure Electron architecture with context isolation and disabled Node integration in the renderer.
- Typed and validated IPC communication between the renderer and main process.
- Relational database design with transactions, indexing, constraints, migrations, and audit logging.
- Offline license activation using RSA digital signatures and machine fingerprinting.
- Role-based authentication for administrators, managers, and cashiers.
- Inventory batch tracking with expiry dates and purchase costs.
- Business intelligence and analytical reporting based on operational data.
- Configurable receipt and invoice printing, barcode scanner support, and LAN API integration.

## Main Features

- Point-of-sale operations, barcode scanning, discounts, and split payments.
- Inventory and batch management.
- Customer management and credit tracking.
- Sales returns linked to original transactions.
- Invoicing with local fiscal information.
- Sales, profitability, and inventory analytics.
- Audit logging and stock movement tracking.

## Engineering & Production

I was the sole developer and product owner, responsible for the complete development lifecycle:

- Requirements analysis and system design.
- Database and application architecture.
- Implementation and testing.
- Deployment and installation.
- Staff training and user feedback.
- Production maintenance, updates, and database migrations.

## Proprietary Software

This repository serves as a public project overview and portfolio reference.

The commercial application's source code, production builds, database, and license-signing tools are proprietary and are not included in this repository.

For the complete technical presentation and demonstration, visit the **[Project Portfolio Website](YOUR_PORTFOLIO_PROJECT_URL)**.
