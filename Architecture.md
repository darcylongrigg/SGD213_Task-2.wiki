

# Architecture

## Overview
This section of the wiki discusses the technical requirements for the Mario Style Sidescroller, what architectural options we have considered to deliver the project, a specific architecture which we will implement, and the reasoning behind the choice.


***

## Architecture Options

### Inheritance
Inheritance based architecture involves a hierarchy of classes that inherit shared behaviour. This method allows for subclasses or child classes to directly inherit the same behaviour from a parent class, allowing for a more streamlined and efficient approach if the child classes must have the same attributes and behaviour as the parent class during development.

One of the strengths of inheritance based architecture is that there is no need to rewrite code numerous times. This allows for a more efficient and risk-free transition when creating new code, which directly saves time and resources there is little to no risk of any coding errors if the code is inherited.

A major downside to inheritance based architecture is that it is limited to one base class inherited, and if the code needs to be tweaked or changed in any way differentiating from the parent class, it will be a lot of work to change it, thus creating inefficiency. Inheritance based architecture is effective when it is suitable, but should not be pushed when other strategies and methods are much more helpful for different scenarios.

### Interface
Interfaces are abstract blueprints that define methods and properties, similar to a set of instructions, but doesn’t define how they are implemented. When a class implements an interface, it is responsible for providing the definition for these methods and properties.

Unlike inheritance, where a class is limited to only inherit from one base class, a class is able to implement multiple interfaces, which allows for flexibility. Using inheritance also avoids repeating code ad multiple scripts and classes are able to share interfaces.

By implementing an inheritance, it guarantees that a class will have certain methods or properties, creating abstraction, and importantly other classes that has implemented the same interface don’t need to know about each other. This allows for a more modular system, where different objects are able to behave similarly (like taking damage or being interacted with) without having a direct relationship with each other.

However, is interfaces are used improperly, they can lead to unnecessary complexity and duplication. Since interface only defines what methods or properties should exist – not how they work – its needed to duplicate the code in each class, unlike inheritance where shared code can live in a base class.


### Component
Component-based architecture breaks down behaviours of entities into single-responsibility components. These components are designed to be swapped in and out of different entities/objects. For example, you may have different components for health, movement, and attack which can be applied to different characters or enemies.

One of the advantages of using a component-based architecture is that it promotes code reusability and once set up it can make creating new entities or objects quite simple. 

One disadvantage is that with a larger project you can eventually end up with a lot of scripts, which becomes a lot harder to keep track of. This also makes it a lot harder to ensure seamless communication between scripts.

***

## Chosen Architecture

The architecture we have chosen to implement in our prototype is component-based. The main reason for choosing this approach was the client’s requirements for editable game systems. The client would like to focus on art and be able to easily navigate and create levels, enemies, and pickups, and by using a component-based system, we will be able to create a flexible and modular game structure that can adapt to the client’s needs.



![UML](https://github.com/user-attachments/assets/b2c52d32-4020-493a-be8d-fce81715ebca)