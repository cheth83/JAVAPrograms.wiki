
**Characteristics of Microservices**  
1. Componentisation via services
1. Organised around Business capabilities
1. Products not projects
1. Smart endpoints and dump pipes
1. Decentralised Governance
1. Decentralised Data management
1. Infrastructure automation
1. Design for failure
1. Evolutionary design
  

**Other concepts**  
* fault isolation
* circuit breaker
* API Gateway  
* BFF (is like an API Gateway for one client)


**Converting monolith to micro services**  
strangler facade pattern  


**Benefits**
* Incremental upgrades
* Simple, decouples codebases
* Independent deployment
* Autonomous teams (own a section of a product from ideation through to production and beyond.)  
(teams need to be formed around vertical slices of business functionality, rather than around technical capabilities. An easy way to do this is to carve up the product based on what end users will see, so each micro frontend encapsulates a single page of the application, and is owned end-to-end by a single team. This brings higher cohesiveness of the teams' work than if teams were formed around technical or “horizontal” concerns like styling, forms, or validation.)  

**Anti Patterns**  
Wrong Cuts  
Shared Persistency  
Shared Libraries  
Direct Communication between Clients and Services  



