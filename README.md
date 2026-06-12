# Matchup Meter

A cricket app that goes one level deeper than live scores: while a match is live,
it shows head-to-head **matchup stats** between the batsmen at the crease and the
current bowler, with three levels of abstraction:

1. **Player vs Player** — e.g. Virat vs Rabada
2. **Player vs Bowler type** — e.g. Virat vs right-arm pace
3. **Player vs Pace/Spin category** — e.g. Virat vs all pace

## Stack

- **Frontend:** React + Tailwind CSS
- **Backend:** Go
- **Database:** MySQL

## Data sources

- **Live match state:** [CricketData.org](https://cricketdata.org) free API
- **Player identity mapping:** Cricsheet `people.csv` register
- **Bowling styles:** ESPNcricinfo (via the `cricketdata` R package, build-time export)
- **Historical ball-by-ball:** Cricsheet internationals match data

Personal project — see the plan for full design and scope.
