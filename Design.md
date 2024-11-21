# Design Patterns Used
## Command
This design pattern allows the requester of an action to be decoupled from the object that performs said action. In this project, the command pattern was applied to facilitate the different commands used throughout the system, such as: Submitting files, Extracting files, Evaluating submissions and Generating feedback.

* **Command** - This defines an interface which represents the **Command** and declares a method to execute a request.

* **Invoker** - This defines a class which represent the **Invoker**. This class holds a command and gets the **Command** interface to execute a request by calling the execute method.

* **JudgeSystem** - This defines a class which represents the **Receiver** and has the knowledge of what to do to carry out the request.

* **CommandProducePDF** - This defines a class which represents a **ConcreteCommand** that implements **Command**. When the **Invoker** calls the execute method, this **ConcreteCommand** will run the action to generate feedback on the **Receiver**.

* **CommandUnzipFiles** - This defines a class which represents a **ConcreteCommand** that implements **Command**. When the **Invoker** calls the execute method, this **ConcreteCommand** will run the action to extract files from the zipped submission on the **Receiver**.

* **JudgePortal** - This defines a class which represents the **Client**. This class creates **ConcreteCommands** and sets a **Receiver** for the command.


## Iterator
This design pattern provides a way to access the elements of an aggregate object without exposing their underlying structure. In this project, the Iterator design pattern was applied to access the files which were extracted from the zipped student submission.   

* **FileContainer** - This defines an interface which represents the **Abstract Aggregate** and declares a method to create the iterator object.

* **FileIterator** - This defines an interface which represents the **Abstract Iterator** and declares the operations that are applied to the collection.

* **FileManager** - This defines a class which represents the **Concrete Aggregate** which implements the **Abstract Aggregate**. This is where the actual files are stored in the data structure.

* **FileParser** - This defines a class which represents the **Concrete Iterator** which implements the **Abstract Iterator**. This defines how the operations are done in the collection to allows for the traversal through filest.

## Facade
This design pattern is used to hide the complexity of different subsystems while providing clients with the functionality they need. In this project, the facade was used to provide the client with the functionality of evaluating submissions, sparing the client the details of unzipping files, processing files, and generating PDFs.

* **JudgeSystem** - This defines a class which represents the facade which is composed of subsystems. " A subsystem may become more flexible and easier to reuse in various contexts, but the amount of configuration and boilerplate code it demands from a client grows ever larger. The Facade attempts to fix this problem by providing a shortcut to the most-used features of the subsystem which fit most client requirements." - refactoring guru. Create facades to define entry points to each level of a subsystem. You can reduce coupling between multiple subsystems by requiring them to communicate only through facades.
* **JudgePortal** - This defines a class which represents the client the Client uses the facade instead of calling the subsystem objects directly, thereby upholding encapsulation and exposes only the functionality required by the client.


# SOLID Principles
## Single Responsibility Principle (SRP)
* Each class has one only one responsibility, such as generating feedback on submission or executing tests. This lowers complexity within the program, as well as avoids unnecessary coupling.

## Open/Closed Principle (OCP)
* The project system is open to extension but closed to modification. There is the ability to add new functionality, such as adding new commands, without changing the existing code.

## Liskov Substitution Principle (LSP)
* Objects of a superclass are replaceable with the objects of their subclass without breaking the application. Overridden methods of a subclass accepts the the same input parameter values of the superclass. The return value of a method in the subclass also complies with the same return value of the method in the superclass.

## Interface Segregation Principle (ISP)
* As opposed to a single general purpose interface, different specific interfaces were implemented. This allows for the system to only depend on and utilize the specific interface which it needs.

## Dependency Inversion Principle (DIP)
* High-level modules depend abstraction, not low-level modules.


# Class Diagram
![Class Diagram](https://github.com/Overly-Optimistic-Procrastinators-II/comp3607project/blob/documentation/images/ClassDiagram.jpeg)
