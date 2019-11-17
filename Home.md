# DotA 2
* 5 on 5
* Map with 3 main "lanes", with "jungle" in between, river runs through the middle of the map
* Base objective, destroy the other team's "base" - big thing in their corner
* Players all choose a single character with different abilities and fight each other to become stronger
* Process of choosing characters is called a "draft" and during this time, players will "pick and ban" characters from the selection pool
* The International is a yearly tournament held every July/August and is the most exclusive and prestigious tournament for the game.  The prize pool for this tournament has broken many records and in recent years has exceeded 20 million dollars.


## Data Collection Process
* [Dota API](https://docs.opendota.com/)
    * Rate limited to 60 requests per minute and 50k per month
1. Initially collected "match_ids" from "Pro Matches" API endpoint for:
    * All International Matches
    * All "Premier" tournaments (prize pool > ~250k, or qualifying tournament for the International)
    * All "Professional" matches (labelled by the API as having the type "professional")

2. Collected "pro_match" metadata from "Pro Matches" API using the match_ids collected from previous step:
    * 3 separate datasets based on categories outlined in Step 1

3. Collected raw "match" data from "Matches" API by using the "match_ids" from step 1
    * 3 separate datasets based on categories outlined in Step 1
    * Also, dataset "samplings" from the larger CSVs by taking the overall dataframe and calling ".sample()" on it


## Data Collected

## Ideas for Processing and Performing Analysis