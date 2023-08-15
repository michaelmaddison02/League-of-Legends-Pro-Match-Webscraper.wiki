I used esports_schema_implementation.sql to implement the schema of the esports database, shown below. It contains three entities: 
- a players table: _contains individual player statistics like position, overall kills, deaths, etc._
- player_share table: _contains how a player performs with respect to their team_
- teams table: _contains team statistics like overall wins, loses, etc._

<img width="627" alt="Screenshot 2023-08-14 at 10 22 53 PM" src="https://github.com/michaelmaddison02/Database-Systems-Final-Project/assets/98431357/8ea7199c-216b-4afc-a0b6-3ea365bf26e8">.  

  
To import the data, I used a combination of the Table Data Import Wizard and SQL. For the esports.team table, I imported data directly from wc_teams_main.csv using the Table Data Import Wizard. For the esports.player and esports.player_share tables, which both rely on data from wc_player_main.csv, I first loaded data from wc_player_main.csv into a dummy table. I then used the following SQL to import data into the respective tables:

> `INSERT INTO esports.players
SELECT player, team, position, kills, deaths, assists
FROM esports.wc_players_main`

> `INSERT INTO esports.player_share
SELECT player, kill_share, share_team_death, gold_diff_10, xp_diff_10
FROM esports.wc_players_main`

Fortunately, the imported data was largely standardized. The only change I made to the data was ensuring that all player and team names were capitalized.

Finally, I answer the following question proposed in Milestone 1: What factors are predictive of a high winrate / killrate player? The subsequent query displays the player statistics of all players who have kill counts larger than the average player kill count. From this query, we can see how attributes like player position, share of team's kills, gold difference by 10 minutes, etc. could be predictive of high killrate players.

> `select * from players
join player_share using (player_name) 
where player_kills > 
	(select avg(player_kills)
	from players);`

<img width="972" alt="Screenshot 2023-08-15 at 10 55 15 AM" src="https://github.com/michaelmaddison02/Database-Systems-Final-Project/assets/98431357/fad624bc-a727-4969-bda1-4d92d94fb896">


