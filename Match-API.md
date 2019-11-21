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

* Premier Raw Match Data - 
    * [https://dota-match-ids.s3.amazonaws.com/raw_match_csvs/premier_raw_match_full.csv](https://dota-match-ids.s3.amazonaws.com/raw_match_csvs/premier_raw_match_full.csv)
    * [https://dota-match-ids.s3.amazonaws.com/raw_match_csvs/premier_raw_match_1000.csv](https://dota-match-ids.s3.amazonaws.com/raw_match_csvs/premier_raw_match_1000.csv)
    * [https://dota-match-ids.s3.amazonaws.com/raw_match_csvs/premier_raw_match_100.csv](https://dota-match-ids.s3.amazonaws.com/raw_match_csvs/premier_raw_match_100.csv)

* Professional Raw Match Data - 
    * [https://dota-match-ids.s3.amazonaws.com/raw_match_csvs/professional_raw_match_full.csv](https://dota-match-ids.s3.amazonaws.com/raw_match_csvs/professional_raw_match_full.csv)
    * [https://dota-match-ids.s3.amazonaws.com/raw_match_csvs/professional_raw_match_1000.csv](https://dota-match-ids.s3.amazonaws.com/raw_match_csvs/professional_raw_match_1000.csv)
    * [https://dota-match-ids.s3.amazonaws.com/raw_match_csvs/professional_raw_match_100.csv](https://dota-match-ids.s3.amazonaws.com/raw_match_csvs/professional_raw_match_100.csv)

### Features
**NOTE**: Features with a "!" before them in the following list are not included in the dataset either because they consume too much space, or because they are features that do not effect the gameplay or performance.

* **match_id**: unique ID used to identify individual matches
* **barracks_status_dire**: bitmap of dire barracks status at the end of a match (63 [111111] = all barracks alive)
* **barracks_status_radiant**: bitmap of radiant barracks status at the end of a match (63 [111111] = all barracks alive)
* **chat[{}]**: collection of chat from the match
* **cluster**: something to do with the region the match was played in
* **cosmetics{ }**: cosmetic items that the players are using for their in-game characters
* **dire_score**: number of kills the Dire team had when the match ended
* **dire_team_id**: unique team_id identifying the team that was playing as Dire
* **draft_timings[{}]**: array of information about the character draft.  Choice, active team, hero id, order, etc.
* **duration**: length of the match
* **engine**: game engine active during game
* **first_blood_time**: time in seconds at which first blood occurred
* **game_mode**: integer corresponding to game mode played ([MAPPING](https://github.com/odota/dotaconstants/blob/master/json/game_mode.json))
* **human_players**: integer with number of human players controlling characters
* **leagueid**: unique ID used to identify the league within which the match was played
* **lobby_type**: integer corresponding to type of lobby match was played in ([MAPPING](https://github.com/odota/dotaconstants/blob/master/json/lobby_type.json))
* **match_seq_num**: integer corresponding to the sequence number of the given match
* **negative_votes**: number of negative votes match replay received in-game
* **objectives{ }**: object containing timestamps of when important in-game events occurred
* **picks_bans{ }**: object containing pick and ban information with hero_ids and the team that picked/banned
* **positive_votes**: number of positive votes match replay received in-game
* **radiant_gold_adv{ }**: Array of the Radiant gold advantage at each minute in the game. A negative number means that Radiant is behind, and thus it is their gold disadvantage.
* **radiant_score**: number of kills Radiant team had when match ended
* **radiant_team_id**: unique team_id identifying the team that was playing as Radiant
* **radiant_win**: boolean of whether the Radiant team won the match
* **radiant_xp_adv**: Array of the Radiant experience advantage at each minute in the game. A negative number means that Radiant is behind, and thus it is their experience disadvantage.
* **skill**: skill bracket assigned to match (null, Normal, High, Very High)
* **start_time**: Unix timestamp of when match began
* **teamfights{ }**: collection of in-game events where multiple players from each team were involved in a fight
* **tower_status_dire**: bitmap representing which Dire towers are still standing at the end of a match (2047 [11111111111] = all towers still alive)
* **tower_status_radiant**: bitmap representing which Radiant towers are still standing at the end of a match (2047 [11111111111] = all towers still alive)
* **version**: internally used by API for parsing data object
* **replay_salt**: salt applied to replay for integrity
* **series_id**: ID for determining which series a match was played in during a tournament/league
* **series_type**: Best of 1 = 0, Best of 2 or 3 = 1, Best of 5 = 2
* **league**: object containing league_id, tier, and name
* **radiant_team{ }**: object containing team_id, name, etc.
* **dire_team{ }**: object containing team_id, name, etc.
* **players[{}]**: array of player stats (MASSIVE OBJECT)
* **patch**: patch version match was played in
* **region**: geographic region match was played in (integer)
* **all_word_counts{ }**: word counts of all chat messages in the match
* **my_word_counts{ }**: word counts of a given player's messages in the match
* **throw**: maximum gold advantage of a player's team if they lost the match
* **loss**: maximum gold disadvantage of a player's team if they lost the match
* **replay_url**: URL for replay of the match