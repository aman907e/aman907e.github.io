---
layout: single
title: "Amandeep Singh"
author_profile: true
---

15+ years in Technology with achievements and engagements in Business and Data Analytics fields and background in Data Quality, Software Quality Assurance through Test Automation.

## [Personal Projects →](/skills-in-action/) 

## Case Studies/Professional Engagements
# Enterprise Corporate Actions Data Platform — Financial Services
Role: Senior IT Business Analyst

## Challenge :
A global financial services firm needed to replace a third-party corporate actions event capture system that was costly, inflexible, and slow to change — even minor updates to vendor hierarchy or configuration required long vendor-side development cycles. The goal was to build an in-house solution aligned to internal security reference data, minimizing data quality and coverage gaps versus the legacy system.

## Approach :
I helped design and document the solution architecture, which broke the problem into smaller, purpose-built data models: a Vendor data model (keyed on vendor identifier), an Event data model (consolidating multiple vendor inputs for a given corporate action per a defined precedence hierarchy), and a Golden Record model that fed downstream publishing.

## My core contributions:
- Created field-level mapping documents from raw vendor data (security ID, market sector, create timestamp, corporate action event type, Source etc) through transformation logic into the target data store
- Built configurable vendor hierarchy tables per data flow to define precedence when multiple vendors reported the same event differently
- Created lookup/reference tables for country, currency, exchange, and event type classifications to standardize and normalize incoming vendor data
- Designed test coverage around 4 KPIs — Accuracy, Completeness, Existence, and Timeliness — to validate the new system against the legacy vendor solution, including handling for incomplete or inaccurate raw data via enrichment techniques and correction-file reprocessing

## Impact:
- Increased event coverage by ~20% over the legacy vendor system
- Reduced data quality issues by ~40%
- Removed dependency on a third-party vendor for hierarchy and configuration changes, shortening  turnaround for future changes

### USAA — ARC Project
System Analyst role focused on data sourcing, cleaning, and stakeholder-facing analysis.

### TCS — Enterprise Quality Assurance
Delivery for PwC, American Express, and U.S. Bank, spanning QA, test automation, and data validation.
