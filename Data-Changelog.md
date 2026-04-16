Use the following format for documenting decisions about RIALTO data:

**XX-XX-2026: Headline about what changed**
* [repo-name] and link to any relevant issue/PR/commit
* Further detail (optional)

***
# Data Changelog

**04-16-2026: Dedupe publications from Dimensions with the same ID**
* [rialto-airflow] https://github.com/sul-dlss/rialto-airflow/pull/837
* Merge publications that don't have a DOI but do have the same Dimensions ID.

**04-14-2026: Dedupe across platforms by PubMed ID and Web of Science ID**
* [rialto-airflow] https://github.com/sul-dlss/rialto-airflow/pull/833
* SUL Pub, OpenAlex, Dimensions, PubMed, and Web of Science may have identifiers from Web of Science or PubMed. Dedupe and merge these publications when relevant. 