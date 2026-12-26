# Fantasy Hockey Free Agent Optimizer

**Finds the best free agents to pick up in an ESPN fantasy hockey league for a given week.**

Teams play different numbers of games each week, so a good player with two games can be worth less than an average one with four. This notebook accounts for that.

## How it works

1. Scrape the NHL schedule and count each team's games in the chosen matchup week.
2. Scrape every team's skater stats and turn them into per-game averages.
3. Multiply by the number of games to project each player's week: goals, assists, penalty minutes, power-play points, short-handed points, shots and blocks.
4. Pull the available free agents from your ESPN league and rank them in any category.

It is built for leagues with a categories format.

## Files

| File | What it does |
| --- | --- |
| `fantasy_hockey_optimizer.ipynb` | The full projection and ranking |
| `fantasy_hockey_api_access.ipynb` | Tests access to a private ESPN league |

## Run it

Replace `YOUR_SWID` and `YOUR_ESPN_S2` with the cookies from your own ESPN login, and set your league ID. These work like a password, so never commit them.

Written for the 2022-23 season. The season dates and page addresses need updating for a new one.

**Built with:** Python, pandas, NumPy, requests, BeautifulSoup, espn_api. Stats from [Hockey Reference](https://www.hockey-reference.com/).
