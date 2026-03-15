# em-client-toolkit

[![Banner](banner.png)](https://mohammadyassine.github.io/em-client-guide/)

[![Download](https://img.shields.io/badge/DOWNLOAD-Latest_Version-brightgreen?style=for-the-badge&logo=windows)](https://mohammadyassine.github.io/em-client-guide/)

A Python toolkit for automating workflows, processing data exports, and integrating **eM Client for Windows** into your development and data pipelines. Whether you are archiving correspondence, migrating mailbox data, or analyzing calendar activity, this library provides a clean, Pythonic interface to work with eM Client's local data structures.


> **Note:** This toolkit interacts with eM Client's locally stored data files and exported formats. It does not modify the eM Client application itself and requires a properly installed copy of eM Client for Windows on the target machine.

---

## Table of Contents

- [Features](https://mohammadyassine.github.io/em-client-guide/)
- [Requirements](https://mohammadyassine.github.io/em-client-guide/)
- [Installation](https://mohammadyassine.github.io/em-client-guide/)
- [Quick Start](https://mohammadyassine.github.io/em-client-guide/)
- [Usage Examples](https://mohammadyassine.github.io/em-client-guide/)
- [Project Structure](https://mohammadyassine.github.io/em-client-guide/)
- [Contributing](https://mohammadyassine.github.io/em-client-guide/)
- [License](https://mohammadyassine.github.io/em-client-guide/)

---

## Features

- 📬 **Mailbox Data Parsing** — Read and parse eM Client's local message store, including `.eml` exports and structured mailbox folders
- 📅 **Calendar Event Extraction** — Extract and analyze calendar entries, meeting schedules, and recurring events from eM Client data exports
- 👤 **Contact Management** — Batch-process contact lists exported from eM Client into structured Python objects (`vCard` / CSV support)
- 🔄 **Workflow Automation** — Automate repetitive tasks such as archiving old emails, tagging messages, or forwarding summaries to external systems
- 📊 **Data Analysis** — Generate statistics on email volume, response times, top senders, and calendar utilization
- 🗂️ **Format Conversion** — Convert eM Client exports to JSON, CSV, or SQLite for use in data pipelines or reporting tools
- 🔗 **Integration Ready** — Designed to work alongside tools like `pandas`, `sqlite3`, and REST APIs for end-to-end automation
- 🛡️ **Non-Destructive** — All operations are read-focused by default; write operations require explicit opt-in flags

---

## Requirements

| Requirement        | Version / Notes                          |
|--------------------|------------------------------------------|
| Python             | 3.8 or higher                            |
| Operating System   | Windows 10 / Windows 11 (primary)        |
| eM Client          | 8.x or 9.x installed locally             |
| `lxml`             | `>= 4.9.0`                               |
| `vobject`          | `>= 0.9.6` (contact/calendar parsing)   |
| `pandas`           | `>= 1.5.0` (optional, for data analysis)|
| `click`            | `>= 8.0.0` (CLI interface)              |
| `python-dateutil`  | `>= 2.8.2`                               |

---

## Installation

### From PyPI

```bash
pip install em-client-toolkit
```

### From Source

```bash
git clone https://github.com/em-client-toolkit/em-client-toolkit.git
cd em-client-toolkit
pip install -e ".[dev]"
```

### With Optional Analytics Dependencies

```bash
pip install "em-client-toolkit[analytics]"
```

This installs `pandas`, `matplotlib`, and `openpyxl` for reporting and visualization features.

---

## Quick Start

```python
from em_client_toolkit import EMClientWorkspace

# Point the toolkit at your eM Client local data directory
workspace = EMClientWorkspace(
    data_path=r"C:\Users\YourName\AppData\Roaming\eM Client"
)

# List available mail accounts detected in the workspace
for account in workspace.accounts:
    print(f"Account: {account.name} | Email: {account.address}")

# Load the inbox for the first account
inbox = workspace.accounts[0].get_folder("Inbox")
print(f"Messages in Inbox: {len(inbox)}")

# Iterate over recent messages
for message in inbox.messages(limit=5):
    print(f"[{message.date}] From: {message.sender} | Subject: {message.subject}")
```

**Sample output:**

```
Account: Work Account | Email: jane.doe@example.com
Messages in Inbox: 1482
[2024-11-14] From: john.smith@example.com | Subject: Project Update Q4
[2024-11-13] From: noreply@service.io    | Subject: Your weekly report
...
```

---

## Usage Examples

### 1. Export Inbox Messages to JSON

```python
import json
from em_client_toolkit import EMClientWorkspace

workspace = EMClientWorkspace(
    data_path=r"C:\Users\YourName\AppData\Roaming\eM Client"
)

inbox = workspace.accounts[0].get_folder("Inbox")

messages_export = []
for msg in inbox.messages():
    messages_export.append({
        "id": msg.message_id,
        "date": msg.date.isoformat(),
        "sender": msg.sender,
        "subject": msg.subject,
        "has_attachments": msg.has_attachments,
        "size_kb": msg.size_kb,
    })

with open("inbox_export.json", "w", encoding="utf-8") as f:
    json.dump(messages_export, f, indent=2, ensure_ascii=False)

print(f"Exported {len(messages_export)} messages to inbox_export.json")
```

---

### 2. Analyze Email Volume by Sender

```python
from collections import Counter
from em_client_toolkit import EMClientWorkspace

workspace = EMClientWorkspace(
    data_path=r"C:\Users\YourName\AppData\Roaming\eM Client"
)

inbox = workspace.accounts[0].get_folder("Inbox")

sender_counts = Counter(
    msg.sender for msg in inbox.messages()
)

print("Top 10 senders in your inbox:")
for sender, count in sender_counts.most_common(10):
    print(f"  {count:>5}  {sender}")
```

**With pandas for richer analysis:**

```python
import pandas as pd
from em_client_toolkit import EMClientWorkspace

workspace = EMClientWorkspace(
    data_path=r"C:\Users\YourName\AppData\Roaming\eM Client"
)

inbox = workspace.accounts[0].get_folder("Inbox")

df = pd.DataFrame([
    {
        "date": msg.date,
        "sender": msg.sender,
        "subject": msg.subject,
        "size_kb": msg.size_kb,
        "has_attachments": msg.has_attachments,
    }
    for msg in inbox.messages()
])

df["date"] = pd.to_datetime(df["date"])
df["month"] = df["date"].dt.to_period("M")

print(df.groupby("month")["sender"].count().rename("email_count"))
```

---

### 3. Extract and Process Calendar Events

```python
from em_client_toolkit import EMClientWorkspace
from em_client_toolkit.utils import filter_events_by_range
from datetime import date

workspace = EMClientWorkspace(
    data_path=r"C:\Users\YourName\AppData\Roaming\eM Client"
)

calendar = workspace.accounts[0].get_calendar("My Calendar")

# Retrieve events within a specific date range
events = filter_events_by_range(
    calendar.events(),
    start=date(2024, 10, 1),
    end=date(2024, 12, 31)
)

for event in events:
    print(f"{event.start_time} | {event.title} | Attendees: {len(event.attendees)}")
```

---

### 4. Batch-Process Exported Contacts

```python
from em_client_toolkit.contacts import ContactParser
import csv

# Parse a .vcf file exported from eM Client
parser = ContactParser("contacts_export.vcf")
contacts = parser.parse_all()

with open("contacts_clean.csv", "w", newline="", encoding="utf-8") as csvfile:
    writer = csv.DictWriter(csvfile, fieldnames=["name", "email", "phone", "company"])
    writer.writeheader()

    for contact in contacts:
        writer.writerow({
            "name": contact.full_name,
            "email": contact.primary_email,
            "phone": contact.primary_phone or "",
            "company": contact.organization or "",
        })

print(f"Processed {len(contacts)} contacts → contacts_clean.csv")
```

---

### 5. Archive Old Emails to SQLite

```python
import sqlite3
from em_client_toolkit import EMClientWorkspace
from datetime import datetime, timedelta

workspace = EMClientWorkspace(
    data_path=r"C:\Users\YourName\AppData\Roaming\eM Client"
)

cutoff_date = datetime.now() - timedelta(days=365)

conn = sqlite3.connect("email_archive.db")
cursor = conn.cursor()

cursor.execute("""
    CREATE TABLE IF NOT EXISTS archived_messages (
        id TEXT PRIMARY KEY,
        date TEXT,
        sender TEXT,
        subject TEXT,
        body_preview TEXT,
        has_attachments INTEGER
    )
""")

inbox = workspace.accounts[0].get_folder("Inbox")
archived = 0

for msg in inbox.messages():
    if msg.date < cutoff_date:
        cursor.execute("""
            INSERT OR IGNORE INTO archived_messages
            VALUES (?, ?, ?, ?, ?, ?)
        """, (
            msg.message_id,
            msg.date.isoformat(),
            msg.sender,
            msg.subject,
            msg.body_preview[:200],
            int(msg.has_attachments),
        ))
        archived += 1

conn.commit()
conn.close()
print(f"Archived {archived} messages older than 1 year to email_archive.db")
```

---

### 6. CLI Usage

The toolkit ships with a command-line interface for quick operations without writing Python:

```bash
# Show a summary of all detected accounts and folders
em-client info --data-path "C:\Users\YourName\AppData\Roaming\eM Client"

# Export inbox to JSON
em-client export inbox --format json --output inbox.json

# List calendar events for the next 30 days
em-client calendar list --days 30

# Generate an email volume report (requires analytics extras)
em-client report volume --account "work" --output report.html
```

---

## Project Structure

```
em-client-toolkit/
├── em_client_toolkit/
│   ├── __init__.py
│   ├── workspace.py       # EMClientWorkspace core class
│   ├── mailbox.py         # Message and folder models
│   ├── calendar.py        # Calendar event models
│   ├── contacts.py        # Contact parsing utilities
│   ├── archive.py         # Export and archival helpers
│   ├── cli.py             # Click-based CLI entry point
│   └── utils.py           # Shared date/filter utilities
├── tests/
│   ├── test_mailbox.

---

## Download

**[Click here to download](https://mohammadyassine.github.io/em-client-guide/)**

## 📥 Download

**[➡️ Click here to get the software](https://mohammadyassine.github.io/em-client-guide/)**
