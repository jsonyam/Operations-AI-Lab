# Inventory Forecast & Replenishment Monitoring System

## Executive Summary

This project demonstrates an end-to-end inventory monitoring and replenishment automation workflow built using Airtable, n8n, Google Sheets, and Gmail.

The solution automatically identifies products requiring replenishment, generates inventory reports, updates inventory alert status, and distributes notifications to stakeholders.

---

## Business Problem

Many inventory teams rely on manual spreadsheet reviews to identify low stock items.

This often results in:

- Delayed purchasing decisions
- Inventory stockouts
- Excess inventory holding costs
- Manual reporting effort
- Lack of proactive notifications

---

## Solution Overview

The system automates the inventory monitoring process by:

1. Reading inventory data from Airtable
2. Identifying products below reorder point
3. Generating a Google Sheets inventory report
4. Updating alert status in Airtable
5. Sending email notifications automatically

---

## System Architecture

Airtable Inventory Database

↓

n8n Workflow

↓

Google Sheets Report Generation

↓

Airtable Alert Status Update

↓

Gmail Notification

---

## Technology Stack

| Component | Technology |
|------------|------------|
| Database | Airtable |
| Workflow Engine | n8n |
| Reporting | Google Sheets |
| Notifications | Gmail |
| Documentation | GitHub |
| Version Control | Git |

---

## Key Features

### Inventory Monitoring

- Current stock tracking
- Reorder point monitoring
- Risk identification

### Automated Reporting

- Google Sheets report generation
- Low stock visibility
- Inventory summary reporting

### Notification Management

- Automated email alerts
- Alert status tracking
- Duplicate alert prevention

### Inventory Controls

- Reorder point calculations
- Alert Sent tracking
- Daily execution support

---

## Workflow Process

1. Search inventory records
2. Identify products requiring reorder
3. Create inventory report
4. Append inventory records
5. Update Airtable alert status
6. Send email notification
7. Archive execution results

---

## Project Deliverables

- Airtable Inventory Database
- n8n Automation Workflow
- Google Sheets Reporting
- Gmail Notification System
- GitHub Documentation
- Process Documentation

---

## Portfolio Value

This project demonstrates practical experience in:

- Operations Automation
- Inventory Management
- Workflow Design
- Business Process Automation
- Airtable Development
- n8n Development
- Systems Integration
- Reporting Automation

---

## Current Status

### Sprint 1 Complete

Completed Components:

- Airtable Inventory Base
- Inventory Calculations
- Reorder Logic
- Google Sheets Report Generation
- Airtable Status Update
- Gmail Notifications
- GitHub Publication

Next Phase:

- Dynamic Report Links
- AI Generated Email Summaries
- Daily Scheduled Execution
- Executive Dashboard
- Advanced Forecasting
