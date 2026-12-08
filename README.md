# PRI source archive

Copies of public source pages that PRI (prikeralam) downloaded to build its datasets, kept here
because the Internet Archive and archive.today cannot save them (the publisher's server refuses their requests,
or a CAPTCHA blocks automated saving). A dataset's `archived_url` points to the folder for its source.

Layout: `<domain>/<source>/<period>/<run_id>/`

- `files/` holds the pages exactly as the publisher's server returned them. They are never edited.
- `manifest.json` gives, for each file, the original URL, the time it was fetched and its SHA-256.

The content belongs to its publisher. It is kept here only as evidence of what the source showed on the
retrieval date. The datasets themselves are published on the PRI website.

| Folder | Publisher | Datasets |
|---|---|---|
| `employment/nrega_mis` | Ministry of Rural Development, MGNREGA MIS (reports R5.1.5 and R14.1, Kerala, 2018-19 to 2025-26) | PRI-EMP-0018, PRI-EMP-0019 |
| `employment/epfo_payroll` | Employees' Provident Fund Organisation, payroll data release of 20 September 2025 | PRI-EMP-0026 |
