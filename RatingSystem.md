
# Notes On RatingSystem

## Terminology

Originally, RatingSystem Protocol was referred to as *DataModel*. The term was too vague and is now only present as an attribute in ranking class and parameters of Observer.handle_observations.

This is a source of confusion. Rating System in literature is closer to the RSTT Inference Protocol. 

The term was chosen because it stores rating. But is to just a container, it has an ordinal that provide interpretation of rating. It offers the whole 'Interact and manipulate' rating infrastructure. So rating system seemed a good name - until I realised the issue.


**TODO**:
Chose one clear good name once and for all before 1.0.0 stable release. 


## GaussianModel

Rating system like openskill and trueskill model player's rating with a mu and a sigma values - a rating and a deviation.
Because Glicko also rates value with a rating and its deviation, and uses similar policy to compute an ordinal value, it was decided to implemented GlickoRating with a mu and sigma value, despite note reflecting the author terminology. 


The benefit of this choice is that a GaussianModel, as a RatingSystem, handles this 3 different ratings with the same default ordinal policy, which makes comparative study 'fair' without parametrization.

The downside is the variable names inconsistency with sources. 
