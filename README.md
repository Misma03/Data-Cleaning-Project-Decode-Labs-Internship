# Data Cleaning Project – Decode Labs Internship

## Project Overview

This repository contains the first task completed as a Data Analytics Intern at Decode Labs. The objective was to clean a raw transactional dataset containing over 2,000 order records using Microsoft Excel, ensuring the data is accurate, consistent, and ready for subsequent analysis.

## Cleaning Methodology

The following data cleaning procedures were performed on the raw dataset:

### 1. Duplicate Detection and Removal

- Applied Conditional Formatting to visually identify duplicate values across the entire dataset.
- Executed the Remove Duplicates function with a specific focus on the `OrderID` column to guarantee each order record was unique.
- Outcome: No duplicate OrderIDs were detected. The dataset was confirmed to be free of redundant entries.

### 2. Missing Value Treatment

- Utilized column filters to systematically scan for null or blank values across all fields.
- Identified that the `CouponCode` column contained significant blank entries, representing orders placed without a promotional code.
- Employed the Go To Special > Blanks feature in combination with Ctrl + Enter to efficiently populate all empty cells in the `CouponCode` column with the value "None".
- Outcome: All essential columns, including `OrderID`, `Date`, `CustomerID`, `Product`, `Quantity`, `UnitPrice`, and `TotalPrice`, had zero missing values.

### 3. Date Format Standardization

- Converted the `Date` column from text-based entries to a valid Excel date format.
- Applied a custom number format to display dates uniformly as `YYYY-MM-DD`, ensuring compatibility for time-series filtering and aggregation.

## Tools Used

- Microsoft Excel
  - Conditional Formatting
  - Remove Duplicates
  - Filter and Sort
  - Go To Special (Blanks)
  - Custom Number Formatting

## Repository Contents

- `Dataset for Data Analytics.xlsx` – The original raw data file (kept as a reference).
- `Dataset_for_Analytics_CLEANED.xlsx` – The final cleaned dataset, ready for analytical processing.

## Project Status

The dataset has been successfully cleaned and standardized. It is now structurally consistent, free of critical missing values, and prepared for the next stages of the analytics workflow, such as pivot table summarization and dashboard creation.

---

**Author:** [Misma Yaseen]  
**Organization:** Decode Labs  
**Date:** July 2026
