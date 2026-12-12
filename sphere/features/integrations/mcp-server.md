---
description: >-
  Connect AI assistants such as Claude and ChatGPT to your Sphere data.
icon: robot
---

# MCP Server

Sphere's MCP server lets your AI assistants such as Claude and ChatGPT answer questions about your tax data, prepare for filings, and reconcile with your billing systems.

## Authentication

1. Add the custom MCP URL `https://mcp.getsphere.com/mcp` to your assistant.
2. Sign in with your Sphere account when prompted.
3. Choose the Organization to connect and approve access. You can connect to one Organization at a time.

Sign-in uses OAuth with your existing Sphere login. No API key or password is required.

### Adding to Claude Code

```bash
claude mcp add --transport http sphere https://mcp.getsphere.com/mcp
```

### Adding to Codex

```bash
codex mcp add sphere --url https://mcp.getsphere.com/mcp
```

## Example questions

* "List my Sphere filings awaiting my approval and their deadlines."
* "Which customers are missing an address?"
* "Summarize tax collected by state for Q3, in USD."
* 
## What it does

The server gives your assistant access to the data you see in the Sphere dashboard, and can make a few changes for you, such as adding a Customer's Tax ID or Exemption Certificate.

* **Read** tools retrieve data. They never change anything in Sphere.
* **Write** tools create or change records. Most assistants ask you to confirm before calling one, and Sphere instructs your assistant to call one only when you ask for that change.

Each call runs as the Sphere user who connected and is limited to the Organization chosen at sign-in. Write tools need the Member role in that Organization and the write access you approved when connecting. Calls count toward your Organization's Sphere API rate limit, which it shares with your API keys. If a call fails, your assistant receives a plain-language message that explains what went wrong. Sphere logs every write call.

### Organizations

| Tool                 | Access | What it does                                                                |
| -------------------- | ------ | --------------------------------------------------------------------------- |
| `list_organizations` | Read   | Return the connected Organization's ID and name, and your role in it. |

### Nexus and registrations

| Tool                        | Access | What it does                                                                                                                                                                                                                                      |
| --------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `list_monitoring`           | Read   | List the regions Sphere monitors for nexus, with progress toward each threshold, estimated tax liability, sales and transaction counts, and physical presence. Exposed regions come first, ordered by estimated tax liability. Filter by status: exposed, approaching exposure or nexus triggered. |
| `list_registrations`        | Read   | List the regions where you are registered or registering, with status, filing frequency and the end of the upcoming filing period.                                                                                                                 |
| `list_unregistered_regions` | Read   | List the regions where you are not registered and have not started a registration, with each region's nexus status.                                                                                                                              |

### Filings

| Tool                          | Access | What it does                                                                                                                                                                                               |
| ----------------------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `list_filings`                | Read   | List Filings by period end date, with Tax Authority, period, frequency, deadline, status, tax payable and taxable sales. Filter by status, such as awaiting approval or overdue, and by date and Tax Authority. |
| `get_filing_details`          | Read   | Retrieve one Filing, including its reporting period, deadline, return generation date, status, tax payable, taxable sales and payee agency.                                                                |
| `list_filing_transactions`    | Read   | List the Transactions included in a Filing.                                                                                                                                                                |
| `list_filing_summary`         | Read   | Report filed amounts per Filing: gross and taxable sales, tax collected and calculated, discounts, penalties, interest, amount paid and fees, in the Filing's currency and in USD.                           |

### Transactions

| Tool                            | Access | What it does                                                                                                                                                         |
| ------------------------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `list_processed_transactions`   | Read   | List Transactions Sphere processed, most recently finalized first. Filter by Customer, status, date, Tax Authority, country, amount and refunds.                     |
| `list_unprocessed_transactions` | Read   | List Transactions Sphere could not process, with the processing error for each. Accepts the same filters.                                                            |
| `search_transactions`           | Read   | Search Transactions by exact external ID, or by partial reference number, Customer name or Customer email.                                                           |
| `get_transaction`               | Read   | Retrieve one Transaction, including its status, dates, region, totals, tax collected and calculated, any processing error, and whether Sphere calculates tax in its region. |
| `list_transaction_line_items`   | Read   | List a Transaction's line items, with Product, amount, discount, taxable amount, tax rate and Product Tax Code.                                                       |

### Customers

| Tool                            | Access | What it does                                                                                                                                                                                       |
| ------------------------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `list_customers`                | Read   | List Customers in name order. Filter by address status, whether they have Transactions, Exemption Certificate, Tax ID status or tax-exempt status.                                                 |
| `search_customers`              | Read   | Search Customers by exact external ID, or by partial name or email. Accepts the same filters.                                                                                                     |
| `get_customer`                  | Read   | Retrieve one Customer, including name, billing source and external ID.                                                                                                                             |
| `get_customers_missing_address` | Read   | List Customers with no billing or shipping address on file.                                                                                                                                        |
| `set_customer_tax_exemption`    | Write  | Turn tax exemption on or off for all of a Customer's Transactions. Sphere recalculates tax on the Customer's Transactions that are not in a filed return. Not available for Orb Customers. |
| `add_customer_tax_id`           | Write  | Add a Tax ID, such as a VAT or GST number, to a Customer. Sphere verifies it with the issuing authority first, then recalculates tax on the Customer's unfiled Transactions.                       |

### Exemption certificates

| Tool                                       | Access | What it does                                                                                                                                                                                                 |
| ------------------------------------------ | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `list_exemption_certificates`              | Read   | List a Customer's Exemption Certificates, with region, source, start and end dates, and status.                                                                                                             |
| `create_exemption_certificate`             | Write  | Add an Exemption Certificate to a Customer for one or more Tax Authorities from one PDF, PNG or JPEG file. Sphere then recalculates tax on the Customer's unfiled Transactions.                              |
| `create_exemption_certificate_upload_url`  | Write  | Create a single-use URL for uploading a certificate file up to 5 MB from your computer. Your assistant uses this for files larger than 1 MB, then passes the upload to `create_exemption_certificate`. |

### Reports

| Tool                         | Access | What it does                                                                                                                                                                |
| ---------------------------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `list_tax_liability_summary` | Read   | Summarize gross, exempt and taxable sales, tax collected, tax calculated and total collected by month and Tax Authority.                        |
