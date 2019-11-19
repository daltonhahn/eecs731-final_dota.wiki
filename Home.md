# DotA 2
* 5 on 5 team-based matches.  Two teams, "Radiant" and "Dire".
* Matches are often played in a "series" (Best of 3, Best of 5, Best of 7, etc.)
* Map with 3 main "lanes", with "jungle" in between, river runs through the middle of the map
* Base objective, destroy the other team's "base" - big thing in their corner
* Players all choose a single character with different abilities and fight each other to become stronger
* Process of choosing characters is called a "draft" and during this time, players will "pick and ban" characters from the selection pool
* The International is a yearly tournament held every July/August and is the most exclusive and prestigious tournament for the game.  The prize pool for this tournament has broken many records and in recent years has exceeded 20 million dollars.


## Data Collection Process
* [Dota API](https://docs.opendota.com/)
    * Rate limited to 60 requests per minute and 50k per month
* API in action [HERE](https://www.opendota.com/)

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
1. Hit API according to the three steps described above and stored collected data in Amazon S3 bucket
    * Bucket has public read access, so everyone should be able to download the data collected
2. Find the links for the data along with some general information on what was collected [HERE](s3-data)

## Ideas for Processing and Performing Analysis
1. Regression: how many kills happened in the game.
2. Bayesian Stats on Picks/Bans
3. Classification using strictly Heroes selected for win/loss
4. Forecasting team to win International the next year according to this year’s results
5. Basic stats on Radiant vs. Dire win/loss
6. Is a hero too powerful based on results of matches and picks?
***
* Patrick - #2
* Natalie - #5
* Gio - #4
* Dalton - #1
* Koyel - 

