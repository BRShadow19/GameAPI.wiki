# Using GameAPI for League of Legends Stats

The URLs for these instructions will be for running on localhost, port 5000. You will need to change them in your HTTP requests for whatever IP and port you run GameAPI on. More commands will be added in the future!

Check out the [example JSON responses](https://github.com/BRShadow19/GameAPI/tree/main/Example%20JSONs)

### Champion Mastery
http://127.0.0.1:5000/league/mastery/SummonerName
<br />
http://127.0.0.1:5000/league/mastery/SummonerName/Count
* SummonerName - The name of the user whose champion mastery stats you would like
* Count (Optional, defaults to 5) - The number of champions you would like mastery stats on

### Summoner Rank
http://127.0.0.1:5000/league/rank/SummonerName/QUEUE
* SummonerName - The name of the user whose ranked stats you would like
* QUEUE - The ranked queue to get information from (SOLO or FLEX)

### Match History
http://127.0.0.1:5000/league/matches/SummonerName
<br />
http://127.0.0.1:5000/league/matches/SummonerName/Count
* SummonerName - The name of the user whose match history you would like
* Count (Optional, defaults to 5) - The number of recent matches to obtain

### Stats for One Match
http://127.0.0.1:5000/league/match/SummonerName/Start
* SummonerName - The name of the user whose match history you would like
* Start - The number of the game to obtain (1 is the most recent match, 2 is second-most recent, and so on)