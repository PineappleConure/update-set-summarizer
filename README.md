# update_set_xml_summarizer

This tool exists for one reason:  
reading ServiceNow update set XMLs by hand is miserable.

After dealing with update sets that are tens of thousands of lines long, I needed a faster way to understand **what an update set actually touches** without scrolling endlessly or missing something important. This script summarizes the contents of an update set XML so I can see the impact immediately.

It does not change the XML. It only reads and reports.

---

## What it does

The script parses a ServiceNow update set XML export and extracts a structured summary of what’s inside, including:

- Tables
- Fields
- Form sections
- Choices
- UI Policies
- Scripts
- UI Actions
- ACLs
- Roles
- Anything that doesn’t clearly fit elsewhere

The output is intended to answer one question quickly:

> “What did this update set really change?”

---

This is especially useful **before previewing or committing update sets**, or when reviewing update sets from someone else.

---

## Usage

1. Export the update set from ServiceNow as XML
2. Run the script
3. Paste the Update Set xml file path to the terminal
