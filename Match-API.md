[API Endpoint](https://api.opendota.com/api/matches/) + "match_id"

## Overview
* Returns data features about a SINGLE match
* API is called with a single, required parameter "match_id"
* In order to collect all relevant match data for the project, this API was called using all match_ids to collect the entirety of the dataset relevant to our study

## Data Collected
* International Raw Match Data - 
    * [https://dota-match-ids.s3.amazonaws.com/raw_match_csvs/international_raw_match_full.csv](https://dota-match-ids.s3.amazonaws.com/raw_match_csvs/international_raw_match_full.csv)
    * [https://dota-match-ids.s3.amazonaws.com/raw_match_csvs/international_raw_match_1000.csv](https://dota-match-ids.s3.amazonaws.com/raw_match_csvs/international_raw_match_1000.csv)
    * [https://dota-match-ids.s3.amazonaws.com/raw_match_csvs/international_raw_match_100.csv](https://dota-match-ids.s3.amazonaws.com/raw_match_csvs/international_raw_match_100.csv)

### Features
* **match_id**: unique ID used to identify individual matches
* **duration**: length of the match
* **start_time**: Unix timestamp of when match began
* **radiant_team_id**: unique team_id identifying the team that was playing as Radiant
* **radiant_name**: name of Radiant team
* **dire_team_id**: unique team_id identifying the team that was playing as Dire
* **dire_name**: name of Dire team
* **leagueid**: unique ID used to identify the league within which the match was played
* **league_name**: name of league
* **series_id**: ID for determining which series a match was played in during a tournament/league
* **series_type**:  Best of 1 = 0, Best of 2 or 3 = 1, Best of 5 = 2
* **radiant_score**: number of kills the Radiant team had when the match ended
* **dire_score**: number of kills the Dire team had when the match ended
* **radiant_win**: boolean of whether the Radiant team won the match
* **radiant**: "whether the team/player/hero was on the Radiant team" (Not sure if this field matters - DH)