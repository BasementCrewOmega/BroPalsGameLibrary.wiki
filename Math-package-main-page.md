This page describes the classes used in the math package and how to use them.

### Classes

The math package contains classes that represent things used in math. Right now there is only one class.

* Vector2D - a class that represents a 2 dimension vector

### Vectors
There is one Vector class, Vector2D, that represents a 2 dimensional vector.

    Vector2D v = new Vector2D(); // creates a vector [0, 0]
    v.getX(); // gets the x component
    v.getY(); // gets the y component

### Operations
Vectors can be scaled, added, multiplied with a dot product, and can return their magnitude. Calling the local version of the methods will change the vector you called the method from instead of returning a new vector.

    Vector2D v1 = new Vector2D(2, 1);
    Vector2D v2 = new Vector2D(-1, 0);

    Vector2D vA = v1.add(v2); // returns a vector [1, 1], the sum of v1 and v2
    Vector2D vS = v1.scale(-4); // returns a vector [-8, -4]
    Vector2D v1dotv2 = v1.dot(v2); // returns the dot product of v1 and v2

    Vector2D v1normal = v1.normalize(); // returns a new normalized vector
    v2.scaleLocal(3); // v2 becomes [-3, 0]