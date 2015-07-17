This page describes the leveldesigner package and how to use it.

### What this package is used for

This package provides classes to make editors for editing 2D worlds. The classes are built from elements in the [javax.swing](http://docs.oracle.com/javase/7/docs/api/javax/swing/package-summary.html) package, so any extension to the base editor should also use that package.

This package is, unfortunately, not very flexible, so if your game has many custom elements to edit and design, then it may be a better idea to design your own level editor.

### Classes

* EditableEntity - Interface that, when implemented on an object, enables that object to be edited in the 2D level editor.
* EditableLevel - Interface that is for levels to be created with this editor. A level is simply a collection of the objects that implemented the EditableEntity interface.
* LevelEditor2DMain - JFrame with level editor components added to it. Should be extended to implement the 'newLevel' function.
* AbstractEditableEntity  - Abstract class that provides position, size, and render layers.
* AbstractEditableLevel - Abstract class that provides an internal 'ArrayList'.