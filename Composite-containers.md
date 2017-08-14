## Usage:
In most simple applications, a single container, like singleton or prototype one might be enough,
for using. Having a set of singletons constructed on behalf of a developer is convenient, yet there
are occurences a single container is not enough. For example when, a set of components rely on a
particular dependency, and more specifically, the dependency they rely upon, should not be shared
across reliant components. In another case, a set of components are stored in a database, in serialized
form, and they are used as dependencies for other components from application.

In such cases use of a single container like singleton or prototype is not enough, since one set
of components should be created by using normal frameworks means, and another set needs to be
fetched from a database, or should not be shared to all dependent components. To solve this problem,
AEDI framework, allows container to be joined and used together, for creation of components. A
component in such a joint container, having a dependency on a prototype component, will have it’s
requirement fullfilled without a problem.

Using as an example car simulation app, the company decided to add a set ”tires” to simulated
cars. For a particular car, each tire installed in it has same properties as other installed in same car.
Registering 4 times same tire is not cost effective. Instead of it, it is better to register component
into a prototype container and use component to supply 4 instances of a tire to a particular car.
Example below shows how two or more containers can be joined together, configured with components,
and used to instantiate required components.
```d
auto container = aggregate( // Create a joint container hosting other two containers
        singleton(), ""singleton"", // Create singleton container, and store it in joint container by "singleton" identity
        prototype(), ""prototype"" // Create prototype container, and store it in joint container by "prototype" identity
    );

with (container.configure(""singleton"")) { // Configure singleton container

    // ...

    register!Car
        .autowire
        .autowire!""color""
        .set!""frontLeft""(lref!Tire)
        .set!""frontRight""(lref!Tire)
        .set!""backLeft""(lref!Tire)
        .set!""backRight""(lref!Tire);
}

with (container.configure(""prototype"")) { // Configure prototype container

    register!Tire // Registering Tire into "prototype" container used by aggregate container
        .set!""size""(17)
        .set!""pressure""(3.0)
        .set!""vendor""(""divine tire"");
}

//...
```
To join one or more containers together, an aggregate container must be created that will host
both of them under the hood. Once aggregate container has all of joint containers registered in it,
the process of registering components takes place.
To register components in joint container, pass the identity of subcontainer (container in joint container)
to `configure` as an argument, and register components for selected subcontainer.
The `configure` function applied to joint container in `with ()` statement
creates a configuration context, that stores the container where components are stored, and
container from which dependencies for those components should be fetched.
In case of joint container, and singleton subcontainer, singleton subcontainer acts as storage while
joint container is used as source for dependencies of registered components.

In the result, the car simulator will be able to use a car, that has 4 different instances of a tire.
Output below shows the constructed car by joint containers.
```d
Uuh, what a nice car, Electric car with following specs:
Size:	Size(200, 150, 300)
Color:	Color(0, 0, 0)
Engine:	app.ElectricEngine
Tire front left:	Tire(17 inch, 3 atm, divine tire)	 located at memory 7FB560C31180
Tire front right:	Tire(17 inch, 3 atm, divine tire)	 located at memory 7FB560C311C0
Tire back left: 	Tire(17 inch, 3 atm, divine tire)	 located at memory 7FB560C31200
Tire back right:	Tire(17 inch, 3 atm, divine tire)	 located at memory 7FB560C31240
```

Notice that each tire is a different object, hence everything is working as we
expected!

Try this example, modify it, play with it to understand how compositing can
help in designing your application.

## Full example:
```d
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
Interface for engines.

An engine should implement it, in order to be installable in a car.
**/
interface Engine {
    
    public {
        
        void turnOn();
        void run();
        void turnOff();
    }
}

/**
A concrete implementation of Engine that uses gasoline for propelling.
**/
class GasolineEngine : Engine {
    
    public {
        
        void turnOn() {
            writeln("pururukVrooomVrrr");
            
        }
        
        void run() {
            writeln("vrooom");
        }
        
        void turnOff() {
            writeln("vrrrPrrft");
        }
    }
}

/**
A concrete implementation of Engine that uses diesel for propelling.
**/
class DieselEngine : Engine {
    
    public {
        
        void turnOn() {
            writeln("pururukVruumVrrr");
            
        }
        
        void run() {
            writeln("vruum");
        }
        
        void turnOff() {
            writeln("vrrrPft");
        }
    }
}

/**
A concrete implementation of Engine that uses electricity for propelling.
**/
class ElectricEngine : Engine {
    public {
        
        void turnOn() {
            writeln("pzt");
            
        }
        
        void run() {
            writeln("vvvvvvvvv");
        }
        
        void turnOff() {
            writeln("tzp");
        }
    }
}

/**
A class representing a car.
**/
class Car {
    
    private {
        Color color_; // Car color
        Size size_; // Car size
        Engine engine_; // Car engine
    }
    
    public {
        
        /**
        Constructor of car.
        
        Constructs a car with a set of sizes. A car cannot of course have 
        undefined sizes, so we should provide it during construction.
        
        Params:
            size = size of a car.
        **/
        this(Size size, Engine engine) {
            this.size_ = size;
            this.engine = engine;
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
            
            /**
            Set engine used in car.
            
            Params:
            	engine = engine used in car to propel it.
            
            Returns:
            	Car
            **/
            Car engine(Engine engine) @safe nothrow {
            	this.engine_ = engine;
            
            	return this;
            }
            
            Engine engine() @safe nothrow {
            	return this.engine_;
            }
        }
        
        void start() {
            engine.turnOn();
        }
        
        void run() {
            engine.run();
        }
        
        void stop() {
            engine.turnOff();
        }
    }
}

/**
A manufacturer of cars.
**/
class CarManufacturer {
    
    public {
        Car manufacture(Size size) { 
            return new Car(size, new DieselEngine()); // Manufacture a car.
        }
    }
}

void drive(Car car, string name) {
    writeln("Uuh, what a nice car, ", name," with following specs:");
    writeln("Size:\t", car.size());
    writeln("Color:\t", car.color());
    writeln("Engine:\t", car.engine());
    
    writeln("Let's turn it on");
    car.start();
    
    writeln("What a nice sound! We should make a test drive!");
    car.run();
    
    writeln("Umm the test drive was awesome, let's get home and turn it off.");
    car.run();
    car.stop();
}

void main() {
    SingletonContainer container = singleton(); // Creating container that will manage a color
    
    with (container.configure) {
        register!Color; // Let's register a default implementation of Color
        
        register!Color("color.green") // Register "green" color into container.
            .set!"r"(cast(ubyte) 0) 
            .set!"g"(cast(ubyte) 255)
            .set!"b"(cast(ubyte) 0);
        
        register!Size // Let's register default implementation of a Size
            .set!"width"(200UL) 
            .set!"height"(150UL)
            .set!"length"(300UL);
        
        register!Size("size.sedan") // Register a size of a generic "sedan" into container
            .set!"width"(200UL) 
            .set!"height"(150UL)
            .set!"length"(500UL);
        
        register!(Engine, GasolineEngine); // Register a gasoline engine as default implementation of an engine
        register!GasolineEngine; // Register a gasoline engine. Note: this engine is not the same gasoline engine from default implementation.
        register!DieselEngine; // Register a diesel engine
        
        register!CarManufacturer; // Let's register a car manufacturer in our container.
        
        register!Car("sedan.engine.default") // Register a car with a default engine.
            .autowire() // Construct Car using default implementation of a size, and engine.
            .autowire!"color"(); // Inject default implementation of a Color.
            
        register!Car("car_manufacturer.product.sedan") // Register a car with gasoline engine
            .factoryMethod!(CarManufacturer, "manufacture")(lref!CarManufacturer, "size.sedan".lref);
        
        register!Car("sedan.engine.electric") // Register a car with electric engine
            .callback(
                delegate (Locator!() loc) { // Let's construct our car using some custom logic that isn't possible to express with a simple construct method call.
                    Car car = new Car(loc.locate!Size, new ElectricEngine());
                    
                    return car; 
                }
            ).callback( // Let's configure newly built car with a custom color.
                delegate (Locator!() loc, Car car) {
                    car.color = loc.locate!Color;
                }
            );
    }
    
    container.instantiate(); // Boot container (or prepare managed code/data).
    
    container.locate!Car("sedan.engine.default").drive("Gasoline car");
    container.locate!Car("car_manufacturer.product.sedan").drive("Manufactured car");
    container.locate!Car("sedan.engine.electric").drive("Electric car");
}
```