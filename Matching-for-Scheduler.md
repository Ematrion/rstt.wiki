# Matching and TieBreaker for Competition 


WIP: I am currently exploring techniques and implementations in a seperated non-publicly hosted project.

## Background & Goals

Matching opponents is a core aspect of competition. In round system, matching is often achieve with alternate scoring system or tiebreaker policy. Matching techniques and usage varies a lot.

Each tournament format has general guidelines in a sport/game of reference. Round-Robin/Swiss-Round in International Chess [FIDE](https://www.fide.com), Single Elimination Bracket for Tennis, [ATP](https://www.atptour.com/en), Double-Elimination Bracket in many esport title (LoL, CS2, etc). Group-stage for football World Cup [FIFA](https://www.fifa.com/en) or Hockey [IIHF](https://www.iihf.com/en/home).

Yet pretty much every sources and tournament organiser uses a technical subtile difference in tie-breaking approach to generate round matching, creating an incredible diversity. Some are not implementable at the moment (using country of origin to generate group stage at world event -> require some meta data on player class).

RSTT aims for simplicity, documentable and customisable simulation. 
Current matching in competition is simple, not necessarily transparent and not easily customisable.

* A tie breaking module would significantly improve the quality.


## Current Implementation

* In general, there is no user friendly way to specify a matching strategy. One need to Inherit from the Competition abstract class and override the *generate_games*  method.

* One can modify the matching by changing the seeding. This allows *accelerated pairing* in SwissRound (https://en.wikipedia.org/wiki/Swiss-system_tournament#Accelerated_pairings) as shown in examples/seedings.py

* The SwissBracket class has a sophisticated tuneable matching approach. (described below). It is a test to understand how general it can be (probably extremely) and if it is 'user-friendly' (probably not at all). The implementation could be *pushed up* to the Competition or even a future Scheduler class.


## Abusive terminology

Again, littérature and usage do not align. There is a distinction to make between tiebreaker and alternative scoring method. They differ in their purpose. Tiebreaker is used for matching, Alternative scoring is used to decide a final standing, as an alternative to a point system base don number of wins. For example Swiss rounds (https://en.wikipedia.org/wiki/Swiss-system_tournament#Procedure) often claim to use the Buchholz tiebreaker (https://en.wikipedia.org/wiki/Buchholz_system). They do not (most of the time). First of all, Buchholz was meant as an alternative scoring system, for final placement. In second, when Swiss round refer to Buchholz, it usually mean the Solkoff system... Yes it is annoying to read and document implementation...


## Define & Document Default Matching

Swiss Rounds uses a lazy matching strategy. try to match player like in a round robin and see if there is a 'round' where no encounter was previously played. This is a O(n) approach that works very well for n < 100. Above 100 it is frequent to have one or more duplicated game in the tournament. Documentation just stay that some errors can occur with the greedy matching approach.

Model documentation can be improved by:

* A tiebreaker module to delegate the matching details and refer to by Scheduler class docstring.

* Choose an Official source to implement a default matching, link the external source.


## TieBreaking source


* http://www.schoolchess.org/old/information/TieBreaks.html
 
* https://madisonchess.com/tiebreakrules

* https://en.wikipedia.org/wiki/Tiebreaker

* https://en.wikipedia.org/wiki/Tie-breaking_in_Swiss-system_tournaments

* https://archive.org/stream/TheOxfordCompanionToChessFirstEditionByDavidHooperKennethWhyld/The%20Oxford%20Companion%20to%20Chess%20-%20First%20Edition%20by%20David%20Hooper%20%26%20Kenneth%20Whyld_djvu.txt

* https://www.chess.com/forum/view/tournaments/for-life-can-t-figure-out-tiebreak-points

**The Oxford Companion To Chess** is a great sources. It is the most complete, most detail and discuss terminology and uses cases. It is hard to read due to typos and old language style. It also is *overkill* as it covers way more than the tiebreak topic.
