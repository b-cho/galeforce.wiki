Welcome to the Sightstone wiki!

# Installation and Setup

First, simply install Sightstone's dependencies using `npm install`. To build the server, run `npm run build`, and run the server using `redis-server & npm start`.

Sightstone relies on environment variables for the port, database type/URI, and Riot API key. These can be set in a `.env` file in the root directory of the repository or can be set using `export` or equivalents.

# Methods

```
import SightstoneModule from 'sightstone';

const Sightstone = new SightstoneModule('config-path'); // Setup a new, configured Sightstone object.
Sightstone.init().then(async () => { // Initialize sightstone

    let summonerData: SummonerInterface = await Sightstone.summoner.fetch.byName(server: string, username: string, endIndex?: number).run();
    let filteredSummoners: SummonerInterface[] = await Sightstone.summoner.filter(query: object, projection?: object | string[]).run();
    Sightstone.summoner.set(summoner: SummonerInterface).run();
    Sightstone.summoner.upsert(summoner: SummonerInterface).run();

    let matchData: MatchInterface = await Sightstone.match.fetch.byId(server: string, matchId: number).run();
    let filteredMatches: MatchInterface[] = await Sightstone.match.filter(query: object, projection?: object | string[]).run();
    Sightstone.match.set(match: MatchInterface).run();
    Sightstone.match.upsert(match: MatchInterface).run();

    let orderedMasteryLeaderboard: object[] = await Sightstone.analysis.mastery.getLeaderboard(champion: number).run();
});
```

