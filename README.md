# Dependency-Injection-

Intro:
--------
is all about creating object in a right way.


using DI we can able to create Lossely coupled application
we can only use the objects rather than creating
a coding pattern in which a class receives the instances of objects it needs (called dependencies) from an external source rather than creating them itself.

what is the drawback of tightly coupled:
-------------------------
unit test becomes very complex
If you rename class you need to update in all files
New feature is updated then the old code will not work then we need to modify it
if you introduce constructor in class then the exisiting code will not work
you can't manage instance

3 Pillars of DI
---------------
Client Class --> uses the object
Service Class --> gives the logic
Injector Class --> where the object is created.


benefits of using DI:
-------------------
Promotes loose coupling
Improves the Maintability(IOC) (Inversion of Control)
Encourage Interface Based Design
Simplifies Object LifeTime Management
Improves Flexibility and Configurabiity


DI can be achieved by interface

Ways to achieve Di:
------
Constructor
Property
Methods
to receive

--------------------------------------
Microsoft.Extensions.DependencyInjection
---------------------------------
is a built in package

all clients are using a same object --> singletion
particular client using a sepearte object --> scoped
new objects everytime --> Transient
