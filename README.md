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
| `agriculture/agcensus_input_survey` | Department of Agriculture and Farmers Welfare, Agriculture Census Input Survey district tables 2A, 2B, 3, 3A, 5A-5D and 9A, Kerala, 1996-97 to 2016-17 (Excel exports) | PRI-AGR-0028, PRI-AGR-0029, PRI-AGR-0030 |
| `education/samanwaya` | KITE, Samanwaya RPWD list page, 2026-27. The other files listed in the manifest are not copied: the vacancy reports name individuals, and the candidate counts include cells that count a single person | PRI-EDU-0018 |
| `justice/kshrc_petitions` | Kerala State Human Rights Commission, Annual Report 2023-24: the two Annexure pages only (yearly petition counts; receipts and payments). The rest of the report names complainants and is not copied | PRI-LAW-0028 |
