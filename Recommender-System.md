
# Extend Package Scope To None field Specific System


The Goal of RSTT is shared by other community in related field of application, The point is to understand how community can interact and benefit from each others in models, research application and make simulation based research grows as a whole. 

## Disclaimer

I have limited knowledge on the subject, this is an *at first glance* impression on RSTT potential scope extension. I do see Sport model and competition ranking as a field-specific variation of recommender system, at least it seems to have many similarities in techniques and methodologies.  No contact was made with authors of after-mentioned papers

## Challenges of Recommendation Simulation


Allison J.B. Chaney addresses challenges for recommandations system simulation. 
**source**: https://arxiv.org/abs/2109.02475

Author highlight simulation as an alternative to understand system, which is exactly RSTT motivations for sports and online-video games.
RSTT has a syntax and terminology suited for the competition field-specificity. However the under-the-hood framework is general. 

In a quick read of the paper, the author identifies the following simulation components:
* user/consumer -> Splayer; user preference -> SPlayer.level (as its the role in simulation). User uncertain of their preference -> PlayerTVS

* recommandation -> SMatch; Choice -> Score  (i.e event with an outcome decided once)

* user selecting items -> Solver (based on player level ~ decision based on preference model)

* Recommandation Generations -> Sheduler
In Section 3. Alternatives To Recommendations, author mention alternatives to generate recommandation with bias. **It corresponds to the interplay seeding - competition that RSTT aims at studying**


## SimuRec

A (still?) ongoing workshop aiming at setting foundation on Simulation Methods for recommender system. 
**source**:https://dl.acm.org/doi/10.1145/3460231.3470938

It explore both the research potential and the simulation models to adopt. 

RSTT has both model foundation and research application with examples of question that can be addressed with simulation.


## Goals

- Understand RSTT Scope application
- Estimate how much work needs to be done to support other field.
- Should it be in the package, or in separated packages


