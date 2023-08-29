# Task 1 

My database currently contains historical, aggregate data about the League of Legends world competitions. While this data is certainly useful for seeing trends and making predictions, it misses out on professional-level games played in the present. Being able to incorporate information about such matches in real time would improve predictions about player and team stats. So, to enhance my database, I plan to create a web scraper that crawls professional League of Legends game statistics websites and incorporates match data as it appears.

### Choosing a Game Statistic Website

The first task was to choose a game statistic website to crawl. The two largest and strongest contenders were Game of Legends (https://gol.gg/) and Leaguepedia (https://lol.fandom.com/). Both provide access to the latest professional matches, but Game of Legends provides a level of granularity in its game statistics that Leaguepedia lacks. In addition to displaying the teams, winner/loser, and in-game champions chosen (which is what Leaguepedia offers), Game of Legends displays also the individual stats for each player for each game. This level of granularity is super useful when trying to make predictions about both players and teams, however, our current database--being built to store aggregate data--was not completely ready to accept this granular data.

### Updating the esports database ERD
So, the next task was to update the schema of my database to allow storage of both aggregate and non-aggregate data. The following highlighted image shows the updated ERD:

<img width="600" alt="Screenshot 2023-08-28 at 11 57 44 AM" src="https://github.com/michaelmaddison02/Database-Systems-Final-Project/assets/98431357/22fc0aea-8024-474f-91e9-d62571904f6e">

Key Changes:
* Simplification of `player_new` table, which now contains only names of professional players
* Introduction of `player_matches` and `matches_data`. These tables now encapsulate data stored in previous `player` and `player_stats` tables.
* Removal of `team table`. Previously stored team data can still be accessed by joining player stats of the same team.


### Building the Web Scraper

Now that our database was ready to accept individual stats for each player for each game, it was time to build the web-scraper. Often, the hardest part of the project can be setting up the environment. While this may not have been the hardest part of my project, it certainly was a time-consuming one. For my IDE, I first tried to use Jupyter Notebook, but it proved difficult to get my two main packages -- selenium (used for web scraper) and pandas (used for structuring the scraped data) -- up and running. When troubleshooting was not looking promising, I moved to Pycharm where I was able to set everything up much more easily.

While building the selenium-based web crawler was time-consuming, fortunately, I did not run into any large issues. For the small issues I did run into, I turned to either chat GTP or Stackoverflow. My goal was to scrape parts of a table from GOL.gg to acquire individual player statistic data. I used the following YouTube videos to learn how to use Selenium (download it, set up the environment, etc.) and then how to efficiently web scrape:
* https://www.youtube.com/watch?v=8dTpNajxaH0&t=411s
* https://www.youtube.com/watch?v=Smf68icE_as
* https://www.youtube.com/watch?v=eD3zwru9pIY&t=269s
* https://www.youtube.com/watch?v=b5jt2bhSeXs

My program scraped data from a number of matches and complied it into a csv file. All such files are visible in the repo. After incorporating this data into the revised Database, this is what the `matches_data` table looked like:

<img width="778" alt="Screenshot 2023-08-29 at 2 58 11 AM" src="https://github.com/michaelmaddison02/Database-Systems-Final-Project/assets/98431357/3ce0ef43-f06e-4421-9db2-f06f1c7d0d9e">

# Task 2

At the beginning of the project, I wanted to know about a player's champion affected their stats. While it certainly contributes to their gameplay, my project did not end up incorporating champion data. That leaves the following questions (and some new ones!):

> _What causes changes to the amount of kills player X gets through different games?_
> 
> <img width="500" alt="Screenshot 2023-08-29 at 3 16 44 AM" src="https://github.com/michaelmaddison02/Database-Systems-Final-Project/assets/98431357/47e547ea-7952-4ff0-a738-9b27a8fb4cff">
>
> From the data, we can see that high level is not always indicative of a high kill rate. Player position and amount of gold are arguably more indicative. 

Reflecting back, I had a great time building the project. After having to restructure my database, I now see how important it is to first look at all data sources and then create a suitable ERD. Moreover, I now see how powerful web scraping can be. Individual match data is not available anywhere but on sites like GOL.gg and Leaguepedia, both of which don't have an api and thus need to be scraped.
