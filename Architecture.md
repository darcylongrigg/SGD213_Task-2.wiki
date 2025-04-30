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
WRITE A DESCRIPTION OF INTERFACE BASED ARCHITECTURE AND TALK ABOUT THE PROS/CONS

- Classes implement shared interfaces declaring behavior
- A class that implements from an interface is responsible for defining the behaviours it inherits. 


### Component
Component-based architecture breaks down behaviours of entities into single-responsibility components. These components are designed to be swapped in and out of different entities/objects. For example, you may have different components for health, movement, and attack which can be applied to different characters or enemies.

Promotes code reusability and once set up it can make creating new entities or objects quite simple. 

One disadvantage is that you can end up with a lot of scripts which is hard to keep track of, as you get more scripts its becomes harder to manage interactions between scripts.

***

## Chosen Architecture
Outline the chosen architecture option and justify why we chose it

Probably will choose component because its a pretty simple game, client isn't a big coder so it'll be best for them, and our team is most comfortable/familiar with it.

Insert Diagrams