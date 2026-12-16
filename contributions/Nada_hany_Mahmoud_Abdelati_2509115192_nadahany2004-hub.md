Contribution — Nada Hany Mahmoud Abdelati
Student ID: 2509115192
GitHub: nadahany2004-hub
Role: Data acquisition, raw survey loading and the audit service

I worked on the parts that bring the raw data into the project and check that the cleaning run is correct before anything is saved. My work came in one pull request (branch fetcher-loader-audit) and is merged into main.

Dataset fetcher (pipeline/fetcher.py)
Downloads all the datasets the project needs: the Stack Overflow surveys (2019–2026), the World Bank PPP and exchange-rate files, and the World Happiness Report.
Downloads run in parallel to save time.
Each file is first saved as .part and renamed only when the download is complete, so a failed download never leaves a broken file behind.
Files that are already on disk are not downloaded again, unless a fresh download is forced.
Writes fetch_manifest.json, which lists every file with its size and SHA-256 checksum, so anyone can check that the raw data was not changed.
Clear errors for failed downloads and for survey years that do not exist.
Survey loader (pipeline/loaders.py)
BoundaryLoader reads each year's survey CSV exactly as it is, without changing any values (cleaning happens later in the pipeline).
Removes the hidden UTF-8 BOM at the start of the files.
Reads the respondent ID as text, so IDs keep their exact form. It supports both ID column names (Respondent in 2019–2020, ResponseId later).
Treats only an explicit list of values (NA, N/A, null, None, ...) as missing.
Adds a survey_year column to every row.
Rejects files with duplicate column names, and reports all missing survey years at once.
Returns the raw row count of each year, which the audit uses to check that no rows were lost.
Audit service (services/audit_service.py)
System status: shows which raw files are present or missing, whether the cleaned data is ready, and the latest run.
Full ingestion: optionally downloads missing files, runs the cleaning pipeline, and checks the results before saving anything:
kept + replays + quarantined = raw rows, in total and for every survey year;
no duplicate (survey_year, response_id) keys;
the number of quarantined records matches the summary.

It then saves the clean data to Parquet and the audit records to DuckDB, and checks that both stores have the same row count.

Audit dashboard data for the Data Trust page: the row waterfall (raw → replays removed → quarantined → kept), the reconciliation status of each year, the history of the last 10 runs, quarantine and review reasons, and countries that could not be matched.
Quarantine search: filtering by run, reason and survey year, with pages and input checks.
