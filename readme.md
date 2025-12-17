# SEC Filing Wordcounts 1993-2000

Word counts extracted from text, pdf, and html files within the SEC corpus from 1993 to 2000, inclusive. [Article](https://medium.com/@jgfriedman99/sec-filing-wordcounts-1993-2000-76930755c750)

lookup/
- accession: accession (int) to id (int) lookup
- term_lookup: term (string) to id (int) lookup

word_count_splits_orc/
 - term_id
 - count_id
 - accession_id

Word counts were split due to size. I experimented with parquet as well as several custom data formats, before settling on ORC. ORC is 1.7gb versus 2.7gb for Parquet.