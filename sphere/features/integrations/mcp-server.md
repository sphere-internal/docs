---
icon: robot
---

# MCP Server

Sphere's MCP server lets your AI assistants such as Claude and ChatGPT answer questions about your tax data, prepare for filings, and reconcile with your billing systems.

## Authentication

**MCP Name:** Sphere

**URL:** `https://mcp.getsphere.com/mcp`

1. Add the custom MCP URL `https://mcp.getsphere.com/mcp` to your assistant.
2. Sign in with your Sphere account when prompted.
3. Choose one Organization to connect and approve Read or Write access. You can connect to one Organization at a time.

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

## What you can do

The server gives your assistant access to the data you see in the Sphere dashboard, and can make updates for you, such as adding a Customer's Tax ID or Exemption Certificate.

* **Read** tools retrieve data. They never change anything in Sphere.
* **Write** tools create or change records. Most assistants ask you to confirm before calling one.

Each call runs as the Sphere user who connected and is limited to the Organization you signed in with. Calls count toward your Organization's Sphere API rate limit, which it shares with your API keys. If a call fails, your assistant receives a plain-language message that explains what went wrong.

### Organizations

<table><thead><tr><th width="260">Tool</th><th width="90">Access</th><th>What it does</th></tr></thead><tbody><tr><td><code>list_organizations</code></td><td>Read</td><td>Show the connected Organization and your role.</td></tr></tbody></table>

### Nexus and registrations

<table><thead><tr><th width="260">Tool</th><th width="90">Access</th><th>What it does</th></tr></thead><tbody><tr><td><code>list_monitoring</code></td><td>Read</td><td>List nexus status by region, ordered by estimated tax liability.</td></tr><tr><td><code>list_registrations</code></td><td>Read</td><td>List regions where you are registered or registering, with filing frequency.</td></tr><tr><td><code>list_unregistered_regions</code></td><td>Read</td><td>List regions where you are not registered, with nexus status.</td></tr></tbody></table>

### Filings

<table><thead><tr><th width="260">Tool</th><th width="90">Access</th><th>What it does</th></tr></thead><tbody><tr><td><code>list_filings</code></td><td>Read</td><td>List Filings by period, status, deadline and Tax Authority.</td></tr><tr><td><code>get_filing_details</code></td><td>Read</td><td>Retrieve a Filing's tax details.</td></tr><tr><td><code>list_filing_transactions</code></td><td>Read</td><td>List the Transactions included in a Filing.</td></tr><tr><td><code>list_filing_summary</code></td><td>Read</td><td>Report filed amounts per Filing, in its currency and in USD.</td></tr></tbody></table>

### Transactions

<table><thead><tr><th width="260">Tool</th><th width="90">Access</th><th>What it does</th></tr></thead><tbody><tr><td><code>list_processed_transactions</code></td><td>Read</td><td>List processed Transactions.</td></tr><tr><td><code>list_unprocessed_transactions</code></td><td>Read</td><td>List unprocessed Transactions with their processing error.</td></tr><tr><td><code>search_transactions</code></td><td>Read</td><td>Search by external ID, reference number, or Customer name or email.</td></tr><tr><td><code>get_transaction</code></td><td>Read</td><td>Retrieve a single Transaction.</td></tr><tr><td><code>list_transaction_line_items</code></td><td>Read</td><td>List a Transaction's line items, including tax rate and Product Tax Code.</td></tr></tbody></table>

### Customers

<table><thead><tr><th width="260">Tool</th><th width="90">Access</th><th>What it does</th></tr></thead><tbody><tr><td><code>list_customers</code></td><td>Read</td><td>List Customers, filtered by address, exemption certificate, Tax ID or tax-exempt status.</td></tr><tr><td><code>search_customers</code></td><td>Read</td><td>Search Customers by external ID, name or email.</td></tr><tr><td><code>get_customer</code></td><td>Read</td><td>Retrieve a single Customer.</td></tr><tr><td><code>get_customers_missing_address</code></td><td>Read</td><td>Find Customers with no address on file.</td></tr><tr><td><code>set_customer_tax_exemption</code></td><td>Write</td><td>Turn a Customer's tax exemption on or off.</td></tr><tr><td><code>add_customer_tax_id</code></td><td>Write</td><td>Add a Tax ID, such as a VAT or GST number, to a Customer.</td></tr></tbody></table>

### Exemption certificates

<table><thead><tr><th width="260">Tool</th><th width="90">Access</th><th>What it does</th></tr></thead><tbody><tr><td><code>list_exemption_certificates</code></td><td>Read</td><td>List a Customer's Exemption Certificates by region.</td></tr><tr><td><code>create_exemption_certificate</code></td><td>Write</td><td>Add an Exemption Certificate to a Customer directly.</td></tr><tr><td><code>create_exemption_certificate_upload_url</code></td><td>Write</td><td>Update an Exemption Certificate to a Customer from an existing document, up to 5 MB in size.</td></tr></tbody></table>

### Reports

<table><thead><tr><th width="260">Tool</th><th width="90">Access</th><th>What it does</th></tr></thead><tbody><tr><td><code>list_tax_liability_summary</code></td><td>Read</td><td>Gross sales, tax collected and tax calculated by month and Tax Authority, optionally in USD.</td></tr></tbody></table>
