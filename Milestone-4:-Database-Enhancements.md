My database currently contains historical, aggregate data about the League of Legends world competitions. While this data is certainly useful for seeing trends and making predictions, it misses out on professional-level games played in the present. Being able to incorporate information about such matches in real time would improve predictions about player and team stats. So, to enhance my database, I plan to create a web scraper that crawls professional League of Legends game statistics websites and incorporates match data as it appears.

The first task was to choose a game statistic website to crawl. The two largest and strongest contenders were Game of Legends (https://gol.gg/) and Leaguepedia (https://lol.fandom.com/). Both provide access to the latest professional matches, but Game of Legends provides a level of granularity in its game statistics that Leaguepedia lacks. In addition to displaying the teams, winner/loser, and in-game champions chosen (which is what Leaguepedia offers), Game of Legends displays also the individual stats for each player for each game. This level of granularity is super useful when trying to make predictions about both players and teams, however, our current database--being built to store aggregate data--was not completely ready to accept this granular data.

So, the next task was to update the schema of my database to allow storage of both aggregate and non-aggregate data. The following highlighted image shows the updated ERD:

<img width="600" alt="Screenshot 2023-08-28 at 11 57 44 AM" src="https://github.com/michaelmaddison02/Database-Systems-Final-Project/assets/98431357/22fc0aea-8024-474f-91e9-d62571904f6e">

Key Changes:
* Simplification of `player_new` table, which now contains only names of professional players
* Introduction of `player_matches` and `matches_data`. These tables now encapsulate data stored in previous `player` and `player_stats` tables.
* Removal of `team table`. Previously stored team data can still be accessed by joining player stats of the same team.

Now that our database was ready to accept individual stats for each player for each game, it was time to build the web-scraper.
