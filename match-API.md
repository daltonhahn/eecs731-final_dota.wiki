[API Endpoint](https://api.opendota.com/api/matches/) + "match_id"

## Overview
* Returns a list of professional matches and general data about the match
* API is called with an optional parameter of "less_than_match_id" which returns 100 matches that have a match_id less than the provided parameter
* In order to collect all relevant pro-match metadata for the project, this API was called using all match_ids to collect the entirety of the dataset relevant to our study

## Data Collected
* International Pro_Match Data - [https://dota-match-ids.s3.amazonaws.com/promatch_csvs/international_promatch_data.csv](https://dota-match-ids.s3.amazonaws.com/promatch_csvs/international_promatch_data.csv)
* Premier Pro_Match Data - [https://dota-match-ids.s3.amazonaws.com/promatch_csvs/premier_promatch_data.csv](https://dota-match-ids.s3.amazonaws.com/promatch_csvs/premier_promatch_data.csv)
* Professional Pro_Match Data - [https://dota-match-ids.s3.amazonaws.com/promatch_csvs/professional_promatch_data.csv](https://dota-match-ids.s3.amazonaws.com/promatch_csvs/professional_promatch_data.csv)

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