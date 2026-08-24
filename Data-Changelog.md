Use the following format for documenting decisions about RIALTO data:

## YYYY-MM-DD: Headline about what changed
* [repo-name] and link to any relevant issue/PR/commit
* Further detail (optional)

***
# Data Changelog

## 2026-08-24: Updated APC dataset to v2
* [rialto-airflow] https://github.com/sul-dlss/rialto-airflow/pull/957
* Hopefully we will see more publications with an APC as a result of these changes since we will have hits for 2024 and 2025 now.


## 2026-07-22: Add Dimensions linkout

* [rialto-airflow] https://github.com/sul-dlss/rialto-airflow/pull/948
* Add linkout (original PDF URL) to data that is harvested from Dimensions


## 2026-06-05: Filter out Open Alex harvested publications
* [rialto-airflow] https://github.com/sul-dlss/rialto-airflow/pull/933
* When publishing data to rialto_reports database use the `*_harvested` columns to filter out everything that was harvested from OpenAlex, irrespective of whether we were able to fill in the metadata from another by platform later. Before we were using the presence of JSON data to do this filtering, which ended up including misattributed publications that were filled in by DOI from other platforms.

## 2026-05-05: Open Access status for preprints
* [rialto-airflow] https://github.com/sul-dlss/rialto-airflow/pull/880
* The open access status for any article of type "preprint" is now set to "preprint" because pre-prints do not have meaningful open access status, even if it is set to a different value in the publication metadata.

## 2026-04-29: Author.updated_at set correctly
* [rialto-airflow] https://github.com/sul-dlss/rialto-airflow/pull/870
* Author.updated_at is now set on insert, and when data is updated as part of the load_authors task.

## 2026-04-27: Map Primary School to Other or Not Available
* [rialto-tableau] https://github.com/sul-dlss/rialto-tableau/issues/76
* Map Primary School to `Not Available` (if the Primary School field is Null) or to `Other` (if the Primary School isn't one of the nine schools of interest).

## 2026-04-16: Dedupe publications from Dimensions with the same ID
* [rialto-airflow] https://github.com/sul-dlss/rialto-airflow/pull/837
* Merge publications that don't have a DOI but do have the same Dimensions ID.

## 2026-04-14: Dedupe across platforms by PubMed ID and Web of Science ID
* [rialto-airflow] https://github.com/sul-dlss/rialto-airflow/pull/833
* SUL Pub, OpenAlex, Dimensions, PubMed, and Web of Science may have identifiers from Web of Science or PubMed. Dedupe and merge these publications when relevant. 