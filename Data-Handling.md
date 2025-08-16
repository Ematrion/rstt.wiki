# Data Loading and Storing


## Background

RSTT readme advertises *Production of large synthetic dataset* as it is possible to generate millions of simulated game results in minutes. The package also enables ranking design implementation, which would typically then be evaluated on datasets, ultimately also on real data.

It is common in research to publish related data - even when a detailed model can be shared, with specific simulation steps to replicate the results. Many time there is a distinction from the data production and the data analysis. the 2nd part can be redo/ verified easier with the associated data. 

Yet RSTT does not offer a simple way to share synthetic data, or load other datasets. 

## Current Options

#### Using real data
User can load dataset using standards like pandas. To evaluate a ranking, A dedicated Observer is then needed to read the data frame.
Not super hard, not convenient

#### Share data
User can write custom data dumper in a safe/simple manner using the many get() methods offered by Competition/Player/Match/Ranking. For one can use pandas to_csv() with the following code snippet:

```python
import pandas as pd
from rstt import Player, LogSolver, RoundRobin, BTRanking

population = Player.create(nb=20)
gt = BTRanking('Groundtruth', players=population)
cup = RoundRobin('test-data-dump', gt, LogSolver())
cup.registration(population)
cup.run()

# player data
gtdf = pd.DataFrame(data=[[player.name(), player.level()] for player in gt],columns=['Name', 'Level'])

# game formating
cup_data = []
for i, round in enumerate(cup.games(by_rounds=True)):
    for game in round:
        cup_data.append([i+1, game.player1(), game.player2(), game.winner()])

# game data
cupdf = pd.DataFrame(data=cup_data, columns=['Round', 'Player1', 'Player2', 'Winner'])
```


## TODO

#### loading
- Select a collections of dataset frequently used for rstt to ease loading and ranking evaluation on.
- Identify potential problematics (for example, different competitors with exact same name -> introduce id in rstt ?)
- Select loaded Elements (Simply offer an observer, or build corresponding player game instances)
- etc.


#### dumping
- Match file format, styling and features labelling of typical dataset
- Identify what element from the simulation should additionally be included (player level AND the level generator?, competition seedings, etc)
- etc.

