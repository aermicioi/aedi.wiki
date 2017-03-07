# Dependencies
This tutorial will show how to register several components, and reference them
as dependencies.

Minimal example, showed us the simplest case of usage. A Color struct that is
registered in container and printed afterwards. Clearly the example didn't show
true purpose of a dependency injection pattern, which is to wire your application's
components between themselves.

Imagine that we have a car, and we want to construct it. Suppose it has three sizes, 
and a color. The most easies way to construct such a car is to instantiate it's
sizes and color right in car's constructor, just like in following example:

```D
class Car {
    private Color color_;
    private Size size;
    
    public this() {
        color_ = Color(255, 255, 100);
        sizes = Size(200, 150, 500);
    }
}
```

Though such solution is working, we will encounter a big problem, when say we will
want to have a car with different color. The solution to the problem is to allow color
and size to be passed from outside into car through constructor or setters.

```D
class Car {
    private Color color_;
    private Size size;
    
    public this(Size size) {
        this.size = size;
    }
    
    public @property void color(Color color) {
        this.color_ = color;
    }
}

void main() {
    Car myCar = new Car(Size(200, 150, 500));
    myCar.color = Color(0, 255, 0);
}
```

It is possible now to configure car to our needs, yet we'd have tons of such
code when number of components will grow, and at some point it will become clunky and hard
to maintain construction and configuration of components. A DI library will eliminate such
problems, since it will do construction and configuration of components instead of us.
Let's proceed with car construction using Aedi library, by creating the container that will
hold all required components:

```D
SingletonContainer container = new SingletonContainer;
```

Now, let's register components needed by car, and the car itself:

```D
    container.register!Color
        .set!"r"(cast(ubyte) 0)
        .set!"g"(cast(ubyte) 255)
        .set!"b"(cast(ubyte) 0);
        
    container.register!Size
        .set!"width"(200UL)
        .set!"height"(150UL)
        .set!"length"(500UL);

    container.register!Car
        .construct(lref!Size)
        .set!"color"(lref!Color);
```

Take a notice at how car was configured:

1. Note first line in car configuration, tells container to register it.
2. The second line, configures car to be constructed using Size component 
        present in container. To denote a dependency present in container
        `lref!Type` was used, which references a component identified by
        it's type in container.
3. Thirld line injects Color component into car.

Once all components are registered in container, it itself should be booted:

```D
    container.instantiate();
```

To be sure that everything was configured correctly let's print the result:

```D
container.locate!Car.print;
```

At end we should see the car:

```D
You bought a new car with following specs:
Size:	Size(200, 150, 500)
Color:	Color(0, 255, 0)
```

Try example in this tutorial. Modify it, play with it to understand how to configure dependencies
between components.

### Full example
```D
module app;

import aermicioi.aedi;
import std.stdio;

/**
A struct that should be managed by container.
**/
struct Color {
    ubyte r;
    ubyte g;
    ubyte b;
}

/**
Size of a car.
**/
struct Size {
    
    ulong width;
    ulong height;
    ulong length;
}

/**
A class representing a car.
**/
class Car {
    
    private {
        Color color_; // Car color
        Size size_; // Car size
    }
    
    public {
        
        /**
        Constructor of car.
        
        Constructs a car with a set of sizes. A car cannot of course have 
        undefined sizes, so we should provide it during construction.
        
        Params:
            size = size of a car.
        **/
        this(Size size) {
            this.size_ = size;
        }
        
        @property {
            
            /**
            Set color of car
            
            Set color of car. A car can live with undefined color (physics allow it).
            
            Params:
            	color = color of a car.
            
            Returns:
            	Car
            **/
            Car color(Color color) @safe nothrow {
            	this.color_ = color;
            
            	return this;
            }
            
            Color color() @safe nothrow {
            	return this.color_;
            }
            
            Size size() @safe nothrow {
            	return this.size_;
            }
        }
    }
}

void print(Car car) {
    "You bought a new car with following specs:".writeln;
    writeln("Size:\t", car.size());
    writeln("Color:\t", car.color()); 
}

void main() {
    SingletonContainer container = new SingletonContainer; // Creating container that will manage a color
    
    container.register!Color // Register color into container.
        .set!"r"(cast(ubyte) 0) // Set red color to 0
        .set!"g"(cast(ubyte) 255) // Set green color to 255
        .set!"b"(cast(ubyte) 0); // Set blue color to 0
        
    container.register!Size // Register a size into container
        .set!"width"(200UL) // As for color set width to 150.
        .set!"height"(150UL)
        .set!"length"(500UL);
        
    container.register!Car // Register a car in container
        .construct(lref!Size) // Construct car using size present in container
        .set!"color"(lref!Color); // Set car color to color present in container.
        
    container.instantiate(); // Boot container (or prepare managed code/data).
    
    container.locate!Car.print; // Get color from container and print it.
}
```