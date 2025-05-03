

# Architecture

## Overview
This section of the wiki discusses the technical requirements for <PROJECT NAME>, what architectural options we have considered to deliver the project, a specific architecture which we will implement, and the reasoning behind the choice.


***

## Architecture Options

### Inheritance
WRITE A DESCRIPTION OF INHERITANCE BASED ARCHITECTURE AND TALK ABOUT THE PROS/CONS

- Hierarchy of classes that inherit shared behavior

- Allows a class to inherit behaviour from a parent class.
- Object Oriented Programming
- Allows shared functionality to be inherited and extended.

### Interface
Interfaces are abstract blueprints that define methods and properties, similar to a set of instructions, but doesn’t define how they are implemented. When a class implements an interface, it is responsible for providing the definition for these methods and properties.

Unlike inheritance, where a class is limited to only inherit from one base class, a class is able to implement multiple interfaces, which allows for flexibility. Using inheritance also avoids repeating code ad multiple scripts and classes are able to share interfaces.

By implementing an inheritance, it guarantees that a class will have certain methods or properties, creating abstraction, and importantly other classes that has implemented the same interface don’t need to know about each other. This allows for a more modular system, where different objects are able to behave similarly (like taking damage or being interacted with) without having a direct relationship with each other.

However, is interfaces are used improperly, they can lead to unnecessary complexity and duplication. Since interface only defines what methods or properties should exist – not how they work – its needed to duplicate the code in each class, unlike inheritance where shared code can live in a base class.


### Component
Component-based architecture breaks down behaviours of entities into single-responsibility components. These components are designed to be swapped in and out of different entities/objects. For example, you may have different components for health, movement, and attack which can be applied to different characters or enemies.

Promotes code reusability and once set up it can make creating new entities or objects quite simple. 

One disadvantage is that you can end up with a lot of scripts which is hard to keep track of, as you get more scripts its becomes harder to manage interactions between scripts.

***

## Chosen Architecture
Outline the chosen architecture option and justify why we chose it

Probably will choose component because its a pretty simple game, client isn't a big coder so it'll be best for them, and our team is most comfortable/familiar with it.

Insert Diagrams
![UML](https://github.com/user-attachments/assets/c6e0467e-d3f7-41c2-b2fb-5a47a304732a)