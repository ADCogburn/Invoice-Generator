---
source_id: S-001
date: 2026-12-13
author: Andrew
channel: Claude project chat
status: incorporated into docs/requirements.md
---

Here's what I know so far. This application needs to be a billing workflow where it pulls in data from around 6, possibly more databases. These are going to have records for services that we completed that need to be billed for. This application should take in this data, clean the data, and present it as reports for the accounts receivable team to review. The accounts receivable team should be able to make certain kinds of edits to it. I'm not entirely sure what that looks like, but it will minimally include adding fees to the invoice. After the accounts receivable has confirmed the invoice, it should be sent out. There are probably multiple ways this can be done, but minimally it would be through email and a list of invoices that the accounts receivable team would have to print out and mail manually. A high-level workflow would look like an extraction. It pulls from those databases I mentioned. It would load those directly into a database that its app would serve. It would sanitize that data, clean it, correct it, and aggregate it into an invoices table on the same database, and then would be viewable. I would want to consider this app as both a web app that the accounts receivable team could access, but currently they use a desktop app and they might prefer that, so I'd want to consider that as well.
