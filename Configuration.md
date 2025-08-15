# Simulation Configuration


## Background

RSTT classes have many default arguments, for example 

```python
player = Player()
```

creates a player with a random level generated with random.gauss(1500, 5000). There is a *distribution* parameters and the distribution *hyper-parameters*.

Furthermore, such parameters could be impact other classes, for example

```python
elo = BasicELo()
```

creates a ranking where the default rating of player is 1500. As a consequences, for large amount of player, the *rating mass* approximates the players *level mass*. For certain experimental setup, it is important, for others it is not. But These parameters alignement can be hard to spot, understand and use properly. It can be extremely hard to track the correctness and cohesion of parameter choices in others people code. 

Consistent parameter usage is important. Documenting precisely simulation model is necessary for reproducible science. 


## Goal

* Simple user interface to tune simulation parameters
* Automatic (is specified) alignement of dependent parameters
* Dump & Load simulation model
* Readable/reviewable model documentation (from the dump)


## Implementation


Currently, there is a config.py file with global variable that aims at these goals. It is a disaster. 
It supports a valid tunable SPlayer classes, but in an unreadable, almost unmaintainable fashion. 
The [player doc](https://rstt.readthedocs.io/en/latest/rstt.player.html) shows the default generation of players.
It works, but I do not see my self going deeper with this approach, and do not encourage it.


## Alternatives


* Explore different 'Settings' python package -> increase dependancies
* Explore class attributes -> first test promising