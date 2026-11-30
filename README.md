# Service 03: Enterprise E-Commerce Order & VIP Concierge Automation

An automated end-to-end Shopify order processing, financial logging, and AI-powered customer onboarding system built with **n8n**, **Shopify Admin API**, **Google Sheets**, **Google Gemini**, and **Gmail**.

## Architecture & Workflow
1. **Shopify Order Trigger (`On order created`)**: Captures real-time order payloads, line items, customer details, and payment status.
2. **Google Sheets Order Ledger (`Append row`)**: Automatically logs every incoming order into a structured central operations ledger (`Order ID`, `Order Number`, `Customer Name`, `Email`, `Product`, `Total Price`, `Payment Status`).
3. **AI Order & VIP Concierge (`Basic LLM Chain` + `Google Gemini`)**: Evaluates order value and generates a personalized HTML order confirmation email—automatically adding a VIP Priority Onboarding note for high-value orders ($100+).
4. **Gmail Automated Dispatch (`Send a message`)**: Delivers the formatted confirmation email directly to the customer's inbox.

## Tech Stack
- **Orchestration**: n8n
- **E-Commerce**: Shopify Custom App / Admin API
- **AI Engine**: Google Gemini Chat Model
- **Database & Comms**: Google Sheets, Gmail API

## Setup Instructions
1. Import `Service 03 - Enterprise E-Commerce Automation System.json` into your n8n instance.
2. Connect your **Shopify**, **Google Sheets**, **Google Gemini**, and **Gmail** credentials.
3. Map your target Google Sheet columns and activate the workflow.
<img width="1669" height="933" alt="image" src="https://github.com/user-attachments/assets/82910746-7a6d-4489-8838-d38e6126f2aa" />
<img width="1444" height="662" alt="image" src="https://github.com/user-attachments/assets/f3e70cc5-cee9-481e-83e3-420f3844116f" />
