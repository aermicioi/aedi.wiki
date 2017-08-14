Aedi is a dependency injection framework. It does provide a set of containers that do
IoC, and an interface to configure application components (structs, objects, etc.) managed by framework.

## Aim

The aim of library is to provide a dependency injection solution that is
feature rich, easy to use, easy to learn, and easy to extend up to your needs.

## Usage

The process of configuring components using Aedi consists of following steps:

- Create a container 
- Register an application component. Any data (struct, object, union, etc) is treated as application component. 
- Write a wiring configuration 
- Repeat process for other components. 
- Boot container 

First of all a container should be created:

```d
SingletonContainer container = singleton();
```

Container is responsible for storing, and managing application's components.

Next, register and configure component into container:
```d
with (container.configure) {

    register!Color // Register color into container.
        .set!""r""(cast(ubyte) 250) // Set red color to 250
        .set!""g""(cast(ubyte) 210) // Set green color to 210
        .set!""b""(cast(ubyte) 255); // Set blue color to 255
}
```

Configuration process begins with `configure` in a with statement and afterwards
component is registered by calling `register` method on container with type of component.
`set` method sets component properties to specific values (setter injection in other words).
Note the example ends in `;` which means that it's end of statement and Color registration/configuration.
Once components are registered and configured, container needs to be booted (instantiated):

```d
container.instantiate();
```

Container during boot operation, will do various stuff, including creation and wiring of components
between them. It is desired to call `container.instantiate()` after all application's components
have been registered into container, though a container can work even without calling it.

Once container is booted, components in it are available for use.
To fetch it use locate method like in following example:
```d
container.locate!Color.print;
```

Try running the example, the output of example will be the Color that was registered in container.
```d
Color is:	Color(250, 210, 255)
```

Full example:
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

void print(Color color) {
    writeln("Color is:\t", color);
}

void main() {
    SingletonContainer container = singleton(); // Creating container that will manage a color
    
    with (container.configure) {
        
        register!Color // Register color into container.
            .set!"r"(cast(ubyte) 250) // Set red color to 250
            .set!"g"(cast(ubyte) 210) // Set green color to 210
            .set!"b"(cast(ubyte) 255); // Set blue color to 255
    }
        
    container.instantiate(); // Boot container (or prepare managed code/data).
    
    container.locate!Color.print; // Get color from container and print it.
}
```