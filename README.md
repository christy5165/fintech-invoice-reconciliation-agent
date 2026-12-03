# Fintech Invoice Reconciliation & Workflow Automation Agent

An Accounts Payable (AP) **3-way matching and invoice reconciliation prototype** built with **Google Gemini (`google-genai`)**, **Pydantic**, **LangGraph**, and **SQLite** for Indian GST invoice workflows.

## Why Pair GenAI with Deterministic Rules?
In financial operations, LLMs are great at extracting structured fields from semi-structured PDFs and explaining anomalies in plain language, while **deterministic Python/SQL checks** handle arithmetic, GST math, duplicate detection, and PO/GRN tolerances without guesswork.

## Workflow Architecture
1. **Multimodal Extraction (`gemini-3.8-flash` / `gemini-3.5-flash-lite`)**: Reads invoice PDFs and extracts structured fields validated against a strict `Pydantic` schema (`ExtractedInvoice`).
2. **Deterministic Reconciliation Engine (`SQLite` + `Python`)**:
   - **Math & GST Check**: Verifies `quantity * unit_price` plus GST rate against `grand_total` (within a ₹1.00 rounding tolerance).
   - **Duplicate Check**: Flags repeated invoice numbers or matching `(po_number, vendor_gstin, grand_total)` records.
   - **3-Way Match & Price Drift**: Checks PO existence, vendor GSTIN, unit price drift (> 2% tolerance), and billed quantity vs. Goods Receipt Note (`GRN`) received quantity.
3. **LangGraph State Machine**: Routes invoices to `auto_approve` or `explain_exception`, generates a concise reviewer summary, and writes every decision to an `audit_logs` table.

## Sample Test Scenarios Included
- **Clean 3-Way Match**: Matches PO and GRN quantities/prices and auto-approves.
- **Quantity Mismatch**: Billed quantity exceeds warehouse GRN received quantity.
- **Price Drift**: Unit price increases above the allowed PO tolerance.
- **GST / Math Error**: Printed grand total does not match line-item calculation + GST.
- **Duplicate Submission**: Repeat invoice or matching PO/amount already processed.

## Tech Stack
- **Python**, **Pydantic**, **SQLite**
- **Google GenAI SDK (`google-genai`)**
- **LangGraph**
- **Google Colab** & **FPDF2** (synthetic test invoice generation)
