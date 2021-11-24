# Issues

## `sort_shapes()`

Must be `O(n*log(n))`... ergo: Merge or Heap.

## `remove_shape()` param, matching behavior

[Asked Tom for clarification](https://uwtgc-sde2021-2022.slack.com/archives/C02FT10SA2Y/p1637733798062500)

Listed with API `remove_shape(Shape)` but description "removes ALL shapes that match the one passed as a parameter".

**Need clarification from Tom on intent!**

First: what exactly is the param?
* A `Shape` subclass, e.g. `Triangle` class itself?
* A string corresponding to a Shape subclass, e.g. `"Triangle"`?
* An instance of such a subclass?

In theory, could support all three possibilities. But likely only one meaning is intended.
* General consensus is that it is an instance.

Second: if an instance, what constitutes a match?
* All instances of that class, e.g. all `Triangle` instances?
* Subset of instances, where instance == given object, i.e. all attributes match, not just type?
  * Would each Shape subclass need to implement `__eq__()`, or will default one suffice?
  * Iirc, default behaves in this manner. But need to confirm.

Important context: `print_shape(Shape)` description is less ambiguous, and suggests the answer:
* Parama is an instance.
* Only type needs to match.

## Unit-test

What test framework to use?
* `unittest` - part of standard library
* `pytest` - third-party, but extremely popular
  * Simpler syntax
  * **Supports capturing stdout for use in test assertions**
* Check what Tom used in prior assignments, e.g. ClockShop.

Tom discussed use of mock implementations of classes used by the class under test.
* Only example given was `Shape` subclass `MockShape`, that would simply return a static value (e.g. zero) for area, perimeter, etc.

Note that `DrawingProgramMain` is exempt from testing.

# Comments

## GUI extra-credit

For now, don't bother with Tkinter (or other) since extra-credit not mentioned. Plus, we are pressed for time.
