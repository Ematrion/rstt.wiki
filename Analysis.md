
# Metrics Calculation in RSTT

I do not consider a priority to support analysis. RSTT primary builds dataset. Python already have a plethora of analytics tools that require minimal efforts to use. RSTT ranking class have a list/dict interface that makes it simple to convert to other data type used by analytic tools


## Example 

The following code snippets was taken in Tutorial 2. and illustrate the usage of script.stats for ranking evaluation.

```python
from scipy import stats
from rstt import BTRanking

# ranking where players ratings are their respectives level().
gt = BTRanking('consensus', population)

print('OpenSkill - GroundTRuth correlation: \n  ', stats.kendalltau(gt[population], os[population]))
print('Elo - GroundTRuth correlation: \n  ', stats.kendalltau(gt[population], elo[population]))
print('OpenSkill - Elo correlation: \n  ', stats.kendalltau(elo[population], os[population]))
```


## Background
**Should RSTT offer built-in tools for evaluations ?** 

* Metrics module

* Visualisations module

* User Doc for standard evaluations


## Sources

Several conventional ranking metrics description can be found in:

* The Evaluation of Rating Systems in Online Free-for-All Games : http://arxiv.org/abs/2008.06787

*The Evaluation of Rating Systems in Team-based Battle Royale Games : http://arxiv.org/abs/2105.14069

And for Scheduler:

* Competitive Balance in Team Sports Games : https://arxiv.org/abs/2006.13763
