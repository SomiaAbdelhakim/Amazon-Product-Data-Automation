# Amazon Product Data Automation

## 📖 Overview
This project is an end-to-end automation built using UiPath REFramework, designed to extract product names from email attachments, search each product on Amazon, and capture key product details. The results are stored in a structured Excel report with a dedicated worksheet for each product and then delivered via email.
The automation is built with Dispatcher and Performer components to ensure scalability, maintainability, and alignment with UiPath best practices.

## 🚀 Features

Email Integration – Extract product lists from incoming email attachments.
Amazon Search – Automate product lookup on Amazon and extract details such as Product Name, Product Link, price, and rating.
Excel Reporting – Store results in a well-structured Excel file with separate worksheets per product.
Automated Delivery – Email the final report to stakeholders.
REFramework Architecture – Robust error handling, retry logic, and transactional processing.

### Architecture

The solution follows the UiPath REFramework with two main components:

1. Dispatcher

  - Reads email attachments for product names.
  - Adds each product as a queue item in Orchestrator.

2. Performer

  - Retrieves queue items from Orchestrator.
  - Searches for each product on Amazon.
  - Extracts key details (title, price, rating, etc.).
  - Writes results into an Excel file with one sheet per product.
  - Sends the final Excel file back via email.

### ⚙️ Setup & Execution Prerequisites

  - UiPath Studio
  - UiPath Orchestrator access
  - Outlook configured for email automation
  - Excel installed

### Steps:
  - Clone the repository into your UiPath projects folder.
  - Open Dispatcher in UiPath Studio:
  - Update Config.xlsx with email details (sender, subject filter, attachment path).
  - Publish and run Dispatcher → Queue items are created in Orchestrator.
  - Open Performer in UiPath Studio:
  - Update Config.xlsx with Amazon URL, output file path, and email details.
  - Update Assets
  - Publish and run Performer → Data is extracted and final report is generated.
  - Verify that the Excel output is created and delivered via email.
