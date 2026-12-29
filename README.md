<div align="center">

<a href="https://github.com/Kwelie-com/accounting"><img src="https://raw.githubusercontent.com/Kwelie-com/accounting/main/public/css/kwelie_logo.png" alt="KWELIE" width="200"/></a>

# KWELIE

**Open-source double-entry accounting — self-hosted, modular, AGPL-3.0.**

[![License](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](https://github.com/Kwelie-com/accounting/blob/main/LICENSE)
[![PHP](https://img.shields.io/badge/PHP-8.3%2B-blue.svg)](https://www.php.net/)
[![Database](https://img.shields.io/badge/Database-SQLite-blue.svg)](https://www.sqlite.org/)

Self-hosted, modular accounting for small business. **Your books, your
server, your data** — with an optional fully managed cloud.

</div>

## Repositories

| Repo | What it is |
|---|---|
| [accounting](https://github.com/Kwelie-com/accounting) | Core application — chart of accounts, journals, VAT, financial periods, financial reports, PDF report designer |
| [AIChat](https://github.com/Kwelie-com/AIChat) | Conversational AI assistant that reads your books and can post entries (local Ollama or OpenAI-compatible) |
| [Bank](https://github.com/Kwelie-com/Bank) | Bank accounts, statement imports, reconciliation |
| [Client](https://github.com/Kwelie-com/Client) | Clients, quotes, invoices, job cards, per-client AR ledger |
| [Supplier](https://github.com/Kwelie-com/Supplier) | Accounts Payable & procurement — RFQ, quotes, purchase orders, goods receipts, supplier invoices |

## Quick start

```
git clone https://github.com/Kwelie-com/accounting
cd accounting/public
php -S localhost:8000 router.php
```

Open <http://localhost:8000> and run the setup wizard — full requirements in
the [accounting](https://github.com/Kwelie-com/accounting) repo's README.

## Managed cloud

Prefer not to run servers? **[KWELIE Cloud](https://kwelie.com)** is the same
software, fully managed — we run the servers, apply updates, and handle
backups. 14-day free trial.

## License & trademark

Everything here is **AGPL-3.0** (see each repo's `LICENSE`). The KWELIE name
and logo are trademarks of Kwelie-com — use the code, but the brand stays
ours. The hosted service is governed by the
[Terms of Service](https://kwelie.com/terms.html).