# Notes On Standing Design


## Class Responsibility

- set constrain, can only store once a player instance
- list like interface
- dict like interface, key-value relation is bijective: rank <-> player
- Automatically sorted list


## Coding Remark

The Standing is implemented as a list[tuple[SPlayer, float]], i.e. the  'list' interface is pretty much free.
The 'dict-like' interface implies 'overloading' overloading methods, including magic one as __getitem__ and __setitem__.

Overloading is achieve by
1. typecheck of user level method
2. user level perform isinstance() filtering to redirect the operation to 'internal mechanism'.

Automatic sorting is achieve by
1. __sort method that implements how the sorting is performed
2. get/set decorator for user level functions that calls __sort methods
3. To avoid sorting an already sorted ranking, state attribute define when to sort the standing


## Enhancement

The standing class is artificially limited to SPlayer and float value. It can be a nice generic class with application outside of the 'Competition' scope.