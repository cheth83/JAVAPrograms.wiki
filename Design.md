by **Business capability**  

**Domain-Driven Design** is an approach to software development that centers the development on programming a domain model that has a rich understanding of the processes and rules of a domain.  
At the heart of this was the idea that to develop software for a complex domain, we need to build Ubiquitous Language that embeds domain terminology into the software systems that we build.  
The book introduced the notion of classifying objects into Entities, Value Objects, and Service Objects and identifying the concept of Aggregates.  
A particularly important part of DDD is the notion of Strategic Design - how to organise large domains into a network of Bounded Contexts.  

**Domain** The subject area on which the application that is being developed applies. When developing an application it is always good to know the context in which it applies. Sometimes there are multiple domains in which an organisation can be active. ex: sales, transport and repairs, etc.  
An organisation can organise itself differently for sub-domains. If you are developing an application for sales, it is best to look at it from “sales”. The language of the developed application will be aligned with the business and the application will make more sense overall.  

**Bounded Context** is a central pattern/important concept in Domain-Driven Design.  
It gives more information on how to deal with large domain models and a large organisation. To deal with a large model you can divide the model into different zones which we call a “Bounded Context”.  
It is the focus of DDD's strategic design section which is all about dealing with large models and teams.  
DDD deals with large models by dividing them into different Bounded Contexts and being explicit about their interrelationships.    
DDD is about designing software based on models of the underlying domain.  
A model acts as a UbiquitousLanguage to help communication between software developers and domain experts.   
It also acts as the conceptual foundation for the design of the software itself - how it's broken down into objects or functions.  
To be effective, a model needs to be unified - that is to be internally consistent so that there are no contradictions within it.  
DDD divides up a large system into Bounded Contexts, each of which can have a unified model - essentially a way of structuring MultipleCanonicalModels.  

**Ubiquitous Language** in Domain Driven Design - the practice of building up a common, rigorous language between developers and users.  
This language should be based on the Domain Model used in the software.  
the language (and model) should evolve as the team's understanding of the domain grows.  
By using the model-based language pervasively and not being satisfied until it flows, we approach a model that is complete and comprehensible, made up of simple elements that combine to express complex ideas.  
Domain experts should object to terms or structures that are awkward or inadequate to convey domain understanding; developers should watch for ambiguity or inconsistency that will trip up design.  

Classification of the different kinds of **domain objects** that you're likely to run into:  
* Entity - Objects that have a distinct identity that runs through time and different representations. You also hear these called "reference objects". Entities are usually big things like Customer, Ship, Rental Agreement.   
* Value objects - Objects that matter only as the combination of their attributes. Two value objects with the same values for all their attributes are considered equal. Value Objects do not live on their own and belong to some Entity. They can be destroyed and created with ease. Entities live on and have history. Values are usually little things like Date, Money, Database Query.  
* Service - A standalone operation within the context of your domain. A Service Object collects one or more services into an object. Typically you will have only one instance of each service object type within your execution context. Services are usually accesses to external resources like Database Connection, Messaging Gateway, Repository, Product Factory.   

not to be confused with,  
Entity is often used to represent a database table or an object that corresponds to a database table.  
Service has the whole Service Oriented Architecture thing going on, as well as service layers in application architecture.  

A **DDD aggregate** is a cluster of domain objects that can be treated as a single unit.  
An example may be an order and its line-items, these will be separate objects, but it's useful to treat the order (together with its line items) as a single aggregate.  

**Context Map** describe the contact between bounded contexts  
* Anti-Corruption layer
* Shared kernel
* conformist
* customer/supplier, etc

Other points:
* DDD seeks to tear down the wall between business and technology.
* DDD puts domain experts and developers on a level playing field.
* DDD insists there should be zero translations between the domain experts, the software developers, and the software.
* you can actually teach the business more about itself.
* A Domain describes a business problem space.


related:
* Big Balls of Mud / monolith
* conway's theory -> systems gets build up as per the organisation structures
* inverse conway's theory for better microservice architecture -> organisation or teams should be based on how you want your system to be built.  

reference:  
https://towardsdatascience.com/what-is-domain-driven-design-5ea1e98285e4  
