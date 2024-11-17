# Design
## Design Patterns Used:
### Command:
//placeholder

### Iterator
This design pattern provides a way to access the elements of an aggregate object without exposing their underlying structure. In this project, the Iterator design pattern was applied to access the files which were extracted from the zipped student submission.   

**FileContainer** - This defines an interface which represents the **Abstract Aggregate** and declares a method to create the iterator object.

**FileIterator** - This defines an interface which represents the **Abstract Iterator** and declares the operations that are applied to the collection.

**FileManager** - This defines a class which represents the **Concrete Aggregate** which implements the **Abstract Aggregate**. This is where the actual files are stored in the data structure.

**FileParser** - This defines a class which represents the **Concrete Iterator** which implements the **Abstract Iterator**. This defines how the operations are done in the collection.

### Observer:
//placeholder

## SOLID Principles
### Single Responsibility Principle (SRP)
* placeholder
### Open/Closed Principle (OCP)
* placeholder
### Liskov Substitution Principle (LSP)
* placeholder
### Interface Segregation Principle (ISP)
* placeholder
### Dependency Inversion Principle (DIP)
* placeholder

## Class Diagram
//Create folder for images in repo and place Class diagram here.
