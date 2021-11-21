# Assignment 4: Inheritance, Composition and More Patterns

Due Wednesday by 11:59pm Points 150 Submitting a file upload File Types zip

## Purpose

This assignment will allow you to work in teams to create a multitude of classes, utilize inheritance, utilize composition, incorporate the Simple Factory and Iterator design patterns, and utilize Python syntax to facilitate these items.
Course Objectives this assignment meets
This assignment satisfies the following course objectives

 * C4: Recognize code smells and refactor code accordingly
 * C7: Design, implement, document and debug a medium complexity program with an object hierarchy that includes interfaces and/or abstract classes and a graphical user interface, given some guidance on the design.
 * C8: Design and implement unit tests for a medium complexity program with an object hierarchy that includes
 interfaces and/or abstract classes.

## Scenario

Your team will create a program that has a class that holds a list/collection of shapes. This class will be named DrawingProgram. Here are the attributes (data) and behaviors (methods) of this class:

**DrawingProgram**

    Attributes(instance fields/data)
        a list/collection of Shapes
        any other data you feel is necessary for the class
    Behaviors(methods)
        a constructor/init that can be passed a list of Shapes or nothing at all
        add_shape(Shape): a method that adds a Shape
        remove_shape(Shape): a method that removes ALL shapes that match the one passed as a parameter -- it should return in integer value to signify how many of that shape was removed
        print_shape(Shape): prints all shapes that match the type of the shape passed in
        sort_shapes(): sorts the list/collection of shapes -- you must use a sort that runs in O(nlogn) for its worst case
            shapes will be sorted first by name, then by area if names are same
        __str__: returns a string representation of each of the shapes -- each shape will be separated from others by a newline (\n)
        get_shape(index): returns the shape at the specified index
        set_shape(index, Shape): replaces the shape at the specified index
        any other behaviors you feel are necessary for the class
    Write a DrawingProgramIterator class that provides the ability to iterate across the collection of shapes in DrawingProgram using a for loop
        See notes/slides on Iterator as well as book chapter "The Iterator Pattern" and the section "The Iterator Protocol"
        assuming drawing_program = DrawingProgram(), the following code should work
        for shape in drawing_program:
            print(shape)

You will also develop an inheritance hierarchy of Shapes. Shape will be an abstract class and must be built via an import of abc. Here are the details of Shape

**Shape** (must use import abc -- see book chapter "When objects are Alike" and section titled "Abstract Base Classes"

    Attributes
        name of shape
    Behaviors
        property to get the name of the shape
            from book see chapter "When to Use Object Oriented Programming" and section titled "Adding behaviors to class data with properties"
        area(): abstract method that will return the area of the given shape
        perimeter(): abstract method that will return the perimeter of the given shape
        draw(): prints the name of the shape followed by the area and perimeter of the shape formatted as follows: "name_of_shape, area: value_of_area, perimeter: value_of_perimeter"(e.g."Circle, area: 3.141592653589793, perimeter: 6.283185307179586")
            Note that building a __str__ method would allow draw() to call this method and print out the results :-)
        any other methods you deem necessary
        NOTE: since you are going to have to sort shapes in DrawingProgram you will likely want to provide necessary features to make it easy to sort your shapes

Shape should have the following child classes. Each of these classes should provide specific implementations of area and perimeter as necessary. Provide specific data for each child class as necessary.

Child classes of Shape

 * Circle
 * Square
 * Rectangle
 * Triangle

Also create a ShapeFactory class. It will be responsible for creating shapes. Anything that wants a shape *should* do it through the ShapeFactory. This class will have a method (or methods if you want) to create appropriate shapes.  Here are the class specifics:

**ShapeFactory**

    Attributes/data
        as you deem necessary, none may be needed
    Behaviors (method(s))
        create_shape(shape name, shape data): creates a shape of the specified type using the necessary data for building that shape and returns that shape
            e.g.: my_shape = ShapeFactory.create_shape("Circle", 2.0), where 2.0 is the radius of the circle
            e.g.: my_shape = ShapeFactory.create_shape("Rectangle", 2.0, 4.0), where 2.0 is length and 4.0 is width
            place the @staticmethod decorator/annotation on top of your create_shape definition to allow you to call it as shown in above examples
            NOTE: If you would like, you can instead have individual create methods for circle, square, triangle, and rectangle. This will get rid of the need for a big nested if else inside create_shape. Thus you could have create_circle, create_square, etc.

For the intents and purposes of this assignment, all shapes should be created via ShapeFactory. Thus any adding of shapes to your DrawingProgram class object must be done through ShapeFactory. This may seem cumbersome, but the point is to leave object creation to a single class. It encapsulates how to create the objects you need.

Create a class called DrawingProgramMain that creates a DrawingProgram, adds shapes to it. Sorts the shapes, adds some more shapes, replaces some shapes, sorts again. With each thing done be sure and include print statements to show what was done.

Finally, create unit tests for all your classes other than DrawingProgramMain. You should write code that tests the following:

    DrawingProgram class functionality
        make sure you demonstrate all required methods behave properly
        make sure you show edge cases for those methods as necessary (e.g. sort operates on empty list of shapes, 1 shape, multiple shapes ascending order, multiple shapes descending order, multiple shapes random order)
    DrawingProgramIterator class functionality
        use of for loop as shown above demonstrates this class works
        be sure and use it with a DrawingProgram object that has no shapes, one shape, then maybe 5 shapes
    Functionality of shape classes
        make sure area and perimeter methods work properly
        make sure your getter name property allows you retrieve the name of the shape
    ShapeFactory class functionality
        make sure it creates and returns all 4 shapes
    As part of testing one item, you will necessarily test other items. This is perfectly fine for our intents and purposes. Just be sure an document what is being tested.

## Submission Instructions

Each team will have a single submission. Place the following in a zip file named with your team member last names:

    Python source files named based on the class they contain
        Each source file should have DocString comments for class and methods in the class
        NOTE: if you would like to zip up your PyCharm project folder and submit it that can substitute for the individual Python source files
    Output capture from running your unit tests
        screen captures are ok that show your tests passed
    Output capture from running your DrawingProgramMain
    A UML class diagram that represents your entire solution
    A readme.txt that contains the following info
        Team member names
        Time it took each person to work on assignment
        What each person worked on
        Any shortcomings/concerns you have with the state of the program
        Any questions you have for Tom

## Recommendations

    Ask Tom questions as necessary to clarify what needs done (he likes helping you)
    Meet and decide who will work on what class(es)
        Make sure you understand what the method signatures of your classes need to be so others can design against your code
    Utilize versioning to share your code. Each team member should put their code on their own branch and make it available to others by pushing work to GitHub regularly
        When something is finished/working add those files to the main branch of your repo (here is one way to do it)

```
$ git checkout main # ensure in main is checked out and active
$ git checkout mybranch file.py
```
