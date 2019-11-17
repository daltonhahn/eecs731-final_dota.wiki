## Match_IDs
* Text files, one match_id per row in the file
* Three text files corresponding to the three categories for analysis (International matches only, Premier matches, Professional matches)
    * **NOTE**: The most exclusive category is "International", the least exclusive is "Professional", this means that ALL International matches also appear in the Professional matches file.

* International Match IDs: [s3://dota-match-ids/match_ids/international_matches.txt](s3://dota-match-ids/match_ids/international_matches.txt)
* Premier Match IDs: []()
* Professional Match IDs: []()

## Pro_Match Metadata
* CSV files, one match per row in file
* Naming conventions of file: "<CATEGORY>_promatch_data.csv"
* CSVs contain basic metadata surrounding a match.  Much of this is useful at a high-level and may be all we need to consider when making our predictions
    * Features: match_id, duration, radiant_team_id, radiant_name, leagueid, series_type, scores, etc.
    * For more in-depth information on features, for Pro Match API, [HERE](pro-match-API)

## Match Data
* CSV files, one match per row in file
* Naming conventions of file: "<CATEGORY>_raw_match_<SIZE>.csv"
* CSVs contain extensive data surrounding a match.  With lots of features, will likely need to do lots of data dumping to get the data in a workable format
    * Features: status of buildings, draft timings, picks and bans, gold and experience statistics, etc.
    * For more in-depth information on features, [HERE](match-API)