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
**NOTE**: Features with a "!" before them in the following list are not included in the dataset either because they consume too much space, or because they are features that do not effect the gameplay or performance.

* **match_id**
* **barracks_status_dire**
* **barracks_status_radiant**
* **chat[{}]**
* **cluster**
* **cosmetics{ }**
* **dire_score**
* **dire_team_id**
* **draft_timings[{}]**
* **duration**
* **engine**
* **first_blood_time**
* **game_mode**
* **human_players**
* **leagueid**
* **lobby_type**
* **match_seq_num**
* **negative_votes**
* **objectives{ }**
* **picks_bans{ }**
* **positive_votes**
* **radiant_gold_adv{ }**
* **radiant_score**
* **radiant_team_id**
* **radiant_win**
* **radiant_xp_adv**
* **skill**
* **start_time**
* **teamfights{ }**
* **tower_status_dire**
* **tower_status_radiant**
* **version**
* **replay_salt**
* **series_id**
* **series_type**
* **league**
* **radiant_team{ }**
* **dire_team{ }**
* **players[{}]**
* **patch**
* **region**
* **all_word_counts{ }**
* **my_word_counts{ }**
* **throw**
* **loss**
* **replay_url**