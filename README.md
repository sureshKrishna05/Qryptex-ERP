# ERP Core

> Lightweight Offline-First Financial Operating System for MSMEs

---

# Overview

ERP Core is a high-performance offline-first ERP platform designed for:

* Retail Businesses
* MSMEs
* Distributors
* Inventory-heavy Businesses
* Accounting Workflows
* GST Billing Systems

The project focuses on:

* lightweight architecture
* low RAM usage
* transaction integrity
* accounting correctness
* recoverability
* auditability
* long-term maintainability

Unlike traditional bloated ERP systems, ERP Core is designed to work reliably even on low-end office hardware.

---

# Core Philosophy

ERP Core is not designed as a simple billing application.

It is designed as:

## A Financial Operating System

The system prioritizes:

* transaction integrity
* financial correctness
* recoverability
* auditability
* offline-first reliability
* low-resource performance

The UI is secondary.
The financial engine is primary.

---

# Technology Stack

## Desktop Framework

* Tauri

## Frontend

* React
* TypeScript
* Zustand
* TanStack Query
* TanStack Table
* TailwindCSS
* Vite

## Backend

* Rust

## Database

* SQLite

## Infrastructure

* AES-GCM Encryption
* ZSTD Compression
* PDF Engine
* ESC/POS Printing Support

---

# System Architecture

```txt
Frontend (Tauri + React)
        ↓
Tauri Command Layer
        ↓
Rust Application Core
        ↓
Domain Services
        ↓
Repositories
        ↓
SQLite Database
```

Architecture Pattern:

## Modular Monolith

Reasons:

* easier deployment
* simpler debugging
* lower infrastructure overhead
* reduced synchronization complexity
* better maintainability during early and mid-stage development

---

# Core ERP Engines

```txt
Core ERP Engine
 ├── Transaction Engine
 ├── Accounting Engine
 ├── GST Engine
 ├── Inventory Engine
 ├── Compliance Engine
 ├── Export Engine
 ├── Print Engine
 ├── Document Engine
 ├── Backup Engine
 ├── Audit Engine
 └── Sync Engine
```

---

# Features

## Billing & GST Engine

* Invoice creation
* Invoice reversal
* Credit notes
* Debit notes
* GST calculation
* CGST / SGST / IGST
* HSN/SAC support
* Payment tracking
* Returns handling
* Roundoff management

---

## Accounting & Ledger Engine

ERP Core follows:

# Double Entry Accounting

Features:

* Journal entries
* Voucher system
* Trial balance
* Profit & Loss
* Balance sheet
* Cash flow tracking
* Audit logs

Important Rule:

```txt
Balances are derived from ledger entries.
Balances are never manually modified.
```

---

## Inventory Engine

* Inventory transaction tracking
* Warehouse support
* Batch management
* Stock valuation
* Low stock alerts
* Stock reconciliation

Supported Transaction Types:

* PURCHASE
* SALE
* RETURN
* DAMAGE
* ADJUSTMENT
* TRANSFER

---

## Party Management

Supports:

* Customers
* Suppliers
* Vendors
* Transporters
* Organizations
* Branches

Each party may possess multiple roles simultaneously.

---

## Compliance Engine

* GST filing exports
* TDS summaries
* ITR reports
* Reconciliation reports
* Compliance validation

---

## Export & Migration System

Supported Formats:

* CSV
* JSON
* Excel
* XML
* PDF
* Tally XML

Migration Support:

* Import from Tally
* Export to Tally
* Bulk migration
* Validation checks

---

## Print Engine

Supports:

* Dot matrix printers
* Thermal printers
* Inkjet printers
* ESC/POS printers
* A4 invoices
* Continuous paper printing

---

## Document Engine

* PDF invoice generation
* Immutable invoice snapshots
* Metadata embedding
* Checksum verification
* Long-term archival support

---

## Backup & Recovery Engine

Backup Flow:

```txt
SQLite Snapshot
    ↓
Compression
    ↓
Encryption
    ↓
Integrity Hash
    ↓
Backup Package
```

Features:

* Encrypted backups
* Restore verification
* Corruption detection
* Auto backup scheduling
* Portable backup packages

---

## Audit Engine

Tracks:

* transaction history
* modification history
* rollback traceability
* user actions
* financial changes

---

# Project Structure

## Frontend

```txt
src/
├── assets/
├── components/
├── hooks/
├── layouts/
├── modules/
│   ├── billing/
│   ├── inventory/
│   ├── ledger/
│   └── reports/
├── services/
├── stores/
├── App.tsx
└── main.tsx
```

---

## Backend

```txt
src-tauri/src/
├── commands/
├── core/
├── db/
│   ├── connection.rs
│   └── repositories/
├── domains/
├── main.rs
└── models.rs
```

---

# Backend Dependencies

```bash
cargo add sqlx --features "sqlite, runtime-tokio-rustls, offline"
cargo add tokio --features "full"
cargo add serde --features "derive"
cargo add serde_json
```

---

# Frontend Dependencies

```bash
npm install zustand @tanstack/react-query @tanstack/react-table
```

---

# Design Principles

ERP Core is designed around:

* immutable financial history
* event-driven transactions
* rollback-safe operations
* modular architecture
* low-resource execution
* offline-first infrastructure
* audit-safe systems

---

# Performance Goals

Target Environment:

```txt
2GB RAM Office Systems
```

Performance Priorities:

* fast startup
* low memory usage
* minimal rendering overhead
* HDD-friendly operation
* lightweight backend execution

---

# Security Philosophy

The ERP system is financial infrastructure.

Security Requirements:

* encrypted backups
* integrity verification
* tamper resistance
* audit logging
* secure local storage
* role-based permissions

---

# Development Roadmap

## Phase 1

Core Foundation

* database schema
* transaction engine
* billing system
* inventory system
* invoice printing

---

## Phase 2

Financial Systems

* ledger engine
* GST engine
* reporting
* PDF generation

---

## Phase 3

Reliability Layer

* backup engine
* recovery engine
* audit system
* migration system

---

## Phase 4

Expansion

* LAN synchronization
* multi-branch support
* cloud backup
* analytics

---

## Phase 5

Advanced Systems

* OCR invoice scanning
* AI analytics
* voice billing
* predictive accounting

---

# Final Architectural Principle

ERP Core prioritizes:

1. Financial Correctness
2. Transaction Integrity
3. Recoverability
4. Auditability
5. Long-Term Maintainability
6. Low-Resource Performance
7. Reliability Under Failure Conditions

The UI can evolve.
The financial architecture must remain permanent and correct.
