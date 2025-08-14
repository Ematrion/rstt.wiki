# Notes On Ranking Design



## Terminology remarks

I consider the scientifical usage of the world *ranking* in the context of competition ambiguous. It is used as synonym of *Rating system* which refers to multiple different aspect of a ranking problematic. Usually it describes statistical inference methods such as Elo, Glicko, TrueSkill and OpenSkill.


In everyday ranking discussion, people have in mind the standard in their favourite sports/games, such as:
* International Football: https://www.fifa.com/en/world-rankings
* Professional Tennis: https://www.atptour.com/en/rankings/singles
* Chess Players: https://ratings.fide.com/top_lists.phtml?list=open
* etc...


We see list of competitors ordered by points computed by a specified method. This leads to the following definition, a Ranking consists of:
* A Standing: an ordered list of competitors
* A Rating type: data assigned to a competitor that represent his inferred skill
* Observations: The set of element that justify a Ranking state change
* An update procedure: include every steps leading to a ranking state changes
* A Rate Method: a function (ratings, observations) -> ratings
* An ordinal function: ordinal(rating) -> ordinal value
* A tiebreaker strategy: tiebreak(ordinal value, rating, ...) -> rank


RSTT Implements a Ranking as a composition-over-inheritance design:
Ranking := (Standing, RatingSystem, Inference, Observer), where Inference is the closest element resembling the literature definition of ranking, and the standing resemble the wikipedia definition of a [ranking](https://en.wikipedia.org/wiki/Ranking)
The RatingSystem, defines the rating type and an ordinal function. The Observer defines both what the Observations are and the update procedure. The inference provides the rate method. 

**NOTE** Currently there is no way for user to customize the tiebreaker policy.


## Class Responsibility

* Ranking offers a friendly and powerful **user interface**
* Ranking should maintain a well defined state. 

The design leads to redundancies issues: competitors are listed in the standing with point and in the RatingSystem with rating.
This introduce challenges to maintain the ranking state and we define:

1. **Container Equivalence** (Union = Intersection):
- (key in ranking.datamodel.ratings) <=> (key in ranking.standing).
- In the code we refer to 'equivalence'

2. **Rank Disambiguity** (point '=' rating):
- ranking.datamodel.ordinal(key) == ranking.standing.value(key) for all keys.
- In the code we refer to 'disambiguity'

This two properties must be satisfied every time a user perform an operation on the ranking.


## Challenges

The ranking interface is extremely similar to the Standing one. Ranking could potentially inherit from the Standing instead of containing one, which would greatly reduce code duplication and simplifies maintenance. However certain operation on a standing are not trivial on a ranking. 

- Inserting a player at a given rank: this is easy done in a standing by assigning to the player the average point of the rank above and below. For a ranking, the disambiguity property can not be solved for non bijective ordinal function (glicko, openskill, trueskill, etc...).


## Code Remarks

- Dedicated decorator are used to maintain the ranking state.
- the forward method should never been decorated. It allows fine tuning the ranking state during an update by overriding it. 


## Optimisation


Automatic sorting of ranking is the main bottleneck of RSTT simulation performances. From my experience, a user feels it when updating a ranking with 100-200+ players. This is fine for the 'sport' in 'tournament'  context where events are small in sizes.

This is annoying for live matchmaking in video games. However, in this context the exact rank is not frequently computed, Online matchmaking tends to either:

- display the ratings for simple value, like elo in online chess or counter-strike.
- assign 'grades' representing percentile bins (silver, gold) when ratings are to complexe to be directly compared, like league of legend.

**TODO**
- assess precisely performances complexity and identify bottlenecks
- reduces Ranking dependancy (for example Competition(..., seeding: Union[list, dict, Standing, Ranking], ...)
- offer a 'Ranking-without-Standing' class
- ...

**Current approach**
- state attributes that decide whether a Standing should be sorted
- a standing.set_protocol to change the state attributes
- a ranking.status to inspect the state attribute.



## Known Issues

1. Reranked Updated Consensus Ranking 

rerank() a Consensus ranking is a powerful feature of the package and allows to precisely define the matching of player based on the model when used as a competition seeding. Yet this feature 'breaks' the purpose of a consensus ranking - rate the player based on the simulation model. 

**Standard Behaviour for Competition seedings**

```python
gt = BTRanking(...)
gt.rerank(...) # 'corrupted state'
gt.update() # 'store state' to how it was before the rerank() call
```

**Case 2: Standard Behaviour for time varying strength player**

```python
pop = PlayerTVS(...) # PlayerTVS is an abstract parent class
gt = BTRanking(...)
for p in p:
  p.update_level() # potentially gt 'corrupted state'
gt.update() # 'restore state' to reflect the new levels
```


**Case 3: seeding with time varying strength**

```python
pop = PlayerTVS(...) # PlayerTVS is an abstract parent class
gt = BTRanking(...)
gt.rerank(...) # 'corrupted stats' for seedings
...
for p in p:
  p.update_level() # potentially gt 'corrupted state'
...
gt.update() # 'restore state' to reflect the new levels
```



After the update, one could expect that the ranking is still 'rerank' based on the previoulsy passed permutation, but applied on the new levels. This is not the case.

This user expectation can arise because for any non-consensual ranking, rerank has a permanent effect, and for inferred ratings, player's level update have no impact on the ranking state, only observations do. 

There is no technical difficulties in fixing the issues, and many different valid approach for it. What is challenging is understanding the user needs and expectation. Basically, I am waiting for the community complains to build a solution with a intuitive syntax
addressing their needs.

