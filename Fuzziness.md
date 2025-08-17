# Introduce Fuzziness in RSTT


## Background

**source**: https://arxiv.org/abs/1703.05201

J. Mazurek presents fuzzy rankings as a generalization of crisp rankings where *decision maker might be unsure about object ranks*. He formerly defines it with a matrix where each columns is a crisp ranking.

For competition, fuzzyness - in the sense of non ordinal strength relationship between opponents is meaningful in many games and sports.

* Counter-Strike: a 5 versus 5 game where teams face each other on a map. There are 7 officials map, each with their own specificity. It is common that teams do not play each of the 7 maps, but focus on 5 to 6 of them, while being really good at 1 maybe 2 of the maps. This leads to very different results when teams face each other in best of 1,3 or 5. 

* Tennis: also has this map effect known as surface. Who was better, Nadal or Federer ? the answer will is likely to be different if you ask precisely about grass or dirt. 

* Chess: Fuzziness arise from asymmetry in the game. The expected score of the Black pieces is lower than the white pieces. This is true for most player, their results depends on the side.


## Research Application

**source**: https://trueskillthroughtime.readthedocs.io/en/latest/man/examples.html

TrueSkill Through Time mention **Multidimensional skills** to model Tennis player strength on difference surfaces. The method they use to rank them, in RSTT terminology, an **Observer**. Which means that, with clean implementation, the idea presented is not limited to TrueSkill but to many ranking system and can be tested for example with OpenSkill.


## Goals

- offer a simple intuitive user interface to make simulation component 'Fuzzy', this include: Player, Match, Solver and Ranking.
- Ideally the approach makes fuzziness usable/compatible with any model implementation.


## Challenges

Implementations must be reviewable - remember RSTT is not a *creative* package.

* What is in scope ? Are meta-based game like moba or TCG included ? I would say no... 

* How to build a consensus ranking ? average rank ? Expected Score in a RoundRobin ?

* How to Solve Match ? When the fuzziness is imposed by the competition (Like Wimbledon is on grass), it is a non-issue. When it is part of the game (like counter-strike) multiple strategy are possible. I would start by using pick-bans and solve the surface(s) first, then to results on the surface. To select the surface(s) Nash Equilibrium seems a reasonable feature to offer (https://en.wikipedia.org/wiki/Nash_equilibrium)

* implementing fuzziness is simple for most classes. Offering a general syntax that scales well and is easy to maintain demands a good understanding of its applications. 