
# Notes On GaussianModel


Rating system like openskill and trueskill model player's rating with a mu and a sigma values - a rating and a deviation.
Because Glicko also rates value with a rating and its deviation, and uses similar policy to compute an ordinal value, it was decided to implemented GlickoRating with a mu and sigma value, despite note reflecting the author terminology. 


The benefit of this choice is that a GaussianModel, as a RatingSystem, handles this 3 different ratings with the same default ordinal policy, which makes comparative study 'fair' without parametrization.

The downside is the variable names inconsistency with sources. 
