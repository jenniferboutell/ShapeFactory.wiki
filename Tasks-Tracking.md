# Tasks

* [JP] ShapeFactory class
* [JP] Shape class
* [Jen] Shape subclasses
* [Jen] DrawingProgram class
  * [JP] sort_shapes()
* [Jen] DrawingProgramIterator class
  * code was on-screen during 11/20 lecture
  * also in book
* [Jen] DrawingProgramMain class
* [JP] unit-tests
  * [ ] ShapeFactory
  * [ ] Shape base class...?
    * Is abstract class, so not clear how this makes sense...
  * [ ] Shape subclasses
  * [ ] DrawingProgram
    * [JP] sort_shapes()
  * [ ] DrawingProgramIterator
  * DrawingProgramMain
    * Not clear whether lends itself to unit-testing
* [JP] UML diagram
* [ ] readme.txt
* [ ] docstrings present in all classes, methods
* [ ] file with output from unit-tests run
* [ ] file with output from program run
* [ ] assemble zip archive

# Big rocks, sticky widgets

## sort_shapes()

Must be O(n*log(n))... ergo: merge or heap.

## remove_shape() param, matching behavior

Listed with API `remove_shape(Shape)` but description "removes ALL shapes that match the one passed as a parameter".

**Need clarification from Tom on intent!**

What exactly is the param?
* A `Shape` subclass, e.g. `Triangle` class itself?
* A string corresponding to a Shape subclass, e.g. `"Triangle"`?
* An instance of such a subclass?

In theory, could support all three possibilities. But likely only one meaning is intended.

If an instance, what constitutes a match:
* All instances of that class, e.g. all `Triangle` instances?
* Subset of instances, where instance == given object, i.e. all attributes match, not just type?

If the latter (instance), does each Shape subclass need to implement `__eq__()`, or will default one suffice?
* Iirc, default behaves in this manner. But need to confirm.

## Unit-test

Use `pytest`, or something else?
* `pytest` is the common go-to for unit-testing in Python.
* Iirc, `pytest` is part of Python standard lib. If not, easy to install.
* Check what Tom used in prior assignments, e.g. ClockShop.

Tom discussed use of mock implementations of classes used by the class under test.
* Only example given was `Shape` subclass `MockShape`, that would simply return a static value (e.g. zero) for area, perimeter, etc.

Note that `DrawingProgramMain` is exempt from testing.

# Comments

## GUI extra-credit

For now, ixnay on Tkinter (or other) since extra-credit not mentioned, and short on time.

