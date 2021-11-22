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
  * [ ] Shape
  * [ ] Shape subclasses
  * [ ] DrawingProgram
    * [JP] sort_shapes()
  * [ ] DrawingProgramIterator
  * x - DrawingProgramMain
    * Not clear whether lends itself to unit-testing
* [JP] UML diagram
* [ ] readme.txt
* [ ] docstrings for classes, methods

## Big rocks, sticky widgets

* sort_shapes() - must be O(n*log(n))... ergo: merge or heap.

* remove_shape(Shape) - is that a Shape subclass (e.g. all Triangle), or all objects == given object?
  * If the latter, will need to implement __eq__().
  * **Need clarification from Tom on intent**

# Comments

## GUI extra-credit

For now, ixnay on Tkinter (or other) since extra-credit not mentioned, and short on time.

## Unit-test

`pytest`...? iirc, is part of Python standard lib; if not, easy to install.

Not clear whether `DrawingProgramMain` needs test, or even could be since it brings together so many pieces.
