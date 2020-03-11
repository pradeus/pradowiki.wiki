TEMA 2

26feb 
Este tema se enfocará en el diagrama de clases y patrones de diseño(Estructura)

UML - Unified Modeling Language: Es un lenguaje estándar para establecer planos de software.
Esta es una notación formal, UML es como los planos de la progra.

SDLC - Software Development Life Cycle **

Habían 3 principales métodos:
 - Booch
 - OOSE(Objected Oriented Software Engeneering)
 - OMT(Object Modeling Tecnique)

Estos se unieron y resultó el UML, previamente explicado, además brindan ayuda para:
 - comunicar
 - visualizar y controlar
 - entender
 - manejar sus posibles debilidades

Modelamos porque es una técnica bien aceptada, ya que es una simplificación de la realidad(Abstracción, si, otra vez...)


Estos diagramas presentan vista estática, ya que solo conceptualiza la posible solución, ya que no puede ver el comportamiento dinámico de esta.

:representación de una clase en google:

diagrama de clases
:tabla relación-función-Notación:
 - association
 - dependency
 - generalization
 - realization
 - usage


Association:
Diferencia entre composicion(relación fuerte) y agregación(relación débil) *****

27feb 

Recibimos una tutoría de sockets y tips que nos ayudaban para la progra que tenemos que entregar 

4 marzo

:diagramas subscription and association:

herramientas para crear diagramas de clase:
 -Microsoft Visio
 -Lucid Chart
 -IBM Rational software Architect
 -Eclipse Plugins
 -DIA

¿Cómo sabemos qué es un buen diseño?
 El POO permite desarrollar buenos diseños para las bases de la programada, al menos permite facilidad para desarrollar sus bases.
 
***************
:scrum diagram:
*************** 

Analysis phase:
 -In this phase you need to do a deeper research to understand what you need to do.
 -Most of the time the investor isnt sure of what he/she wants.
 -You can use user stories.(helps to find requirements, as user i want to... as admin i want to... etc)

Prototypes: prototypes are the basic version of the solution.

Don't rely 100% in design, things change throughout the development of the software.(final version is not usually the same as his first versions)

Finding associations can lead you to remove old classes or add new classes.
Classes who don't associate with nothing are just a waste of memory.

then...
 Add attributes and methods to each identified class.

_____________________
---DESIGN PATTERNS---
_____________________

 There are few rules that you've got to know to develop in Java.
 It is a general reusable solution, it usually helps for software design.
 A pattern is a proven solution for a problem.
 Design patterns use usually known by many software professionals across the world.

They can be classified as two criteria:
 -Purpose
 -Scope

Purpose reflect what a pattern does
Scope specifies if the pattern applies to classes or objects

Creational: Oriented to creation of objects
Structural: Deals with the composition of the clases or objects
Behavioral: Characterize the ways in which classes or objects interact and distribute responsibility

6mar

*quiz 2 - cierre de clase de poo*

Creational patterns:
 - Abstracts are the instantiation process(simplification)
 - Help make a system indipendent of how its objects are created, composed and represented
It has two main focuses; 
 *-Encapsulates the knowledge about which concrete classes the system uses
 *-Hides how instances of the classes are created and put together

SINGLETON: there must be exactly one instance of a class and it must be accessible from a well-known access point

ABSTRACT FACTORY:
 -Defined structure(web research**)
 -Helps to find easily the by ordering objects as families(co-dependent group of classes)//
 -Normally a single instance of a ConcreteFactory is created, composed and represented
 -A system should be configured with one of multiple families of products
 -A family of related product objects is designed to be used together and you need to enforce this constraint
 -You want to provide a class library of products and you w//
 -Helpful for GUI

STRUCTURAL PATTERNS:(structure research**)
 Are concerned with how classes and objects are composed to frome larger structures.
 Describe ways to compose objects to realize new functionalities.
 Change compositions at run-time.

FACADE:(structure research**)
 Provide a unified interface to a set if interfaces in a subsystem. Facade defines a higher level interface that makes subsystem, easier to use.

 collabs:
 -Clients communicae with the subsystem by sending requis to Facade, which forwards to the appropiate

 Apply when:
 when you want to provide a simple GUI to a complex system
 You want to give a simple default view
 Facade decouples the subsystem from clients
 You want to define an entry point into a subsystem while hiding complexity
 (Facade is and old version of modern code merch)
 -CONSEQUENCES OF FACADE
 system usage becomes less complicated
 
ADAPTER
 Purpose: it aloud two classes to work together which were not meant to work together(not compatible)
 
BEHAVIORAL PATTERNS:
 They're concerned with algorithms and the assignment of responsabilities between objects
 Describe the patterns of communication between classes or objects
 Let you concentrate on the interconnection between objects
 (observer structure research)
 it's applied when...
An abstractions has two aspects: one dependent on the other
A change to one object requires changing others and you don't know how many other are.
 
HMWK
research - what is an achitectural pattern.
(Model view controller)

11marzo

bootstrap(research)

ARCHITECTURAL PATTERNS:
 -Before design starts, softwae architects define the architecture of the system
 -Architecture involves defining the components of the system. Components are the pieces of the system.

 (search architectural patterns as example)

MVC = Model view controller 
 -MVC is the one of the most common architectural patterns
 -MODEL: Stores data that is retreived to the controller and displayed in the view. When a change in data occurs, the controller updates the model.
(**persistent data research**)
 -VIEW: Requests information from the model that it uses to generate an output representation to the user.
 -CONTROLLER: Controller sends commands to the model to update the model's state. It can also sends commands to the view to update the representation of the model
