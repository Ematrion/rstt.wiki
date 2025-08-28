# Notes On Scheduler

Improving Scheduler is a **mid-term priority**


This document discuss the concepts, challenges and future enhancement possibilities behind automatic game generation methods offered by the package. I expect this module to be to most enjoyable feature from a user perspective - It is the source of the dataset production.


## Goals

* **User friendly**: intuitive interface, simple to use

* **Modularity**: every where a scheduler is used, it should be possible to switch it with **any similar** scheduler. 

* **Customisation**: matching strategies (+ seedings/ratings), number of games, game mode

* **Composition**: It should be possible to compose/pipe scheduler to run automatically more complex ecosystem. 

* **INPUT**: Participants and *data for decision* (ranking/ratings for matching, solver for game outcomes)

* **OUTPUT**: a bunch of games with scores. Can also have a standing

* **Side Effect**: A scheduler can modify instances passed. For example, if a player tracks its history, or collect earnings. Or if a player has a time varying skill, his level could be different before and after the execution.
 

## Competition

Base class for tournament style scheduler. A simple definition goes like: A scheduler bounded in time (start + end) and space (a priori defined number of participants and final number of games).

The run method is the main feature of the class and its implementation follows a state-machine logic. 


```mermaid
flowchart LR
    subgraph Start["start()"]
        direction TB
        seedings["Freeze Seedings"]
        initialise["_initialise()"]
        
        seedings --> initialise
    end
    subgraph Play["play()"]
        generate["generate_games()"]
        outcomes["play_games(games)"]

        subgraph Edit["edit(games)"]
            direction TB
            track["Track Games"]
            update["_update()"]
            condition["_end_of_stage()"]
            
            track --> update
            update --> condition
        end

        condition --["false"]--> generate
        generate --> outcomes
        outcomes --> track
    end
    subgraph Trophies["trophies"]
        direction TB
        standing["_standing"]
        collect["Tracking"]

        standing --> collect
    end

    initialise --> generate
    condition --["true"]--> standing
```

One user customisation improvement is in tie breaking policies, which would affect the "Generate Games" step. The SwissBracket generate_games method is a prototype for such customisation. The class takes 4 parameters providing function that contribute to the generation of new encounter:

- step1: convert a list of index into a list of paired index (**matching**)
- step2: convert index into Player (**seeding** -> results in an ideal collections of encounters)
- step3: **generate** multiple options (in case step2 is not possible, for example some encounter already happened)
- step4: **evaluate** the best option to be played.

From my experience, It is not needed to use all 4 parameters at once. Most case I am aware of can be obtained by either (matching + generator), which works well for bracket-tournament, or (seedings + evaluator) which works well for round-tournament.

## Match-Making

I did once implement (in a personal project) a simple skilled-based live matchmaking for RSTT that works nicely.
I will try to upload a code snippet for it.


## Scheduler

A simple definition: **Automatic game generation procedure**. 


There is no current implementation of Scheduler. I expect there will be an (abstract?) parent of both Competition and Matchmaking and a Protocol in the stypes module. I prefer the work bottom -> top approach. I.e first implement a few different matchmaking system then a parent generalised matchmaking. Only then merge matchmaking and competition into a Scheduler.

#### Expected Benefit of a Scheduler class:

* Code readability, function signature

* Simple generalized game production workflow

* Reduce code duplication

* Reduce concrete class responsability

* Reduce user effort to implement custom Scheduler


#### Design Idea









 Ideally - long term devellopement project - it should be possible to compose/pipe scheduler to run automatically more complex ecosystem. In real world, events are rarely independent. For example, a regional football league qualify its winner for promotion. At the highest national division, winner qualifyies for a continental event that intern can qualify for worlds events. 