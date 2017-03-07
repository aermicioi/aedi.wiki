# Aedi, a dependency injection library.

Aedi is a dependency injection library. It does provide a set of containers that do
IoC, and an interface to configure application components (structs, objects, etc.) 

## Aim
The aim of library is to provide a dependency injection solution that is
feature rich, easy to use, easy to learn, and easy to extend up to your needs.

## Usage
The process of configuring components using Aedi consists of following steps:

1. Create a container
2. Register an application component. Any data (struct, object, union, etc) is treated as application component.
3. Write a wiring configuration.
4. Repeat process for other components.
5. Boot container.

First of all a container should be created:
```d
    SingletonContainer container = new SingletonContainer;
```

Container is responsible for storing, and managing application's components.

Next, register component into container:
```d
    container.register!Color
```

Component is registered by calling .register method on container with type of component.
Note, that in example we do not end the statement. That's because component should be 
configured next:
```d
        .set!"r"(cast(ubyte) 250)
        .set!"g"(cast(ubyte) 210)
        .set!"b"(cast(ubyte) 255);
```

.set method configures component properties to specific values (setter injection in other words).
Note the example ends in `;` which means that it's end of statement and Color registration/configuration.
Once components are registered and configured, container needs to be booted (instantiated):
```d
    container.instantiate();
```

Container during boot operation, will do various stuff, including creation and wiring of components
between them. It's important to call `container.instantiate()` after all application's components 
have been registered into container, otherwise it is not guaranteed that application will work correctly.

Once container is booted, components in it are available for use. 
To fetch it use `locate` method like in following example:
```d
container.locate!Color.print;
```

Try running the example, the output of example will be the Color that was registered in container.
```
Color is:	Color(250, 210, 255)
```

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

void print(Color color) {
    writeln("Color is:\t", color);
}

void main() {
    SingletonContainer container = new SingletonContainer; // Creating container that will manage a color
    
    container.register!Color // Register color into container.
        .set!"r"(cast(ubyte) 250) // Set red color to 250
        .set!"g"(cast(ubyte) 210) // Set green color to 210
        .set!"b"(cast(ubyte) 255); // Set blue color to 255
        
    container.instantiate(); // Boot container (or prepare managed code/data).
    
    container.locate!Color.print; // Get color from container and print it.
}
```