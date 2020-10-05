**POJO** is an acronym for Plain Old Java Object. The name is used to emphasize that the object in question is an ordinary Java Object (simple, lightweight), not a special object, and in particular not an Enterprise JavaBean.  

**JavaBean** is a POJO that is serializable, has a no-argument constructor, and allows access to properties using getter and setter methods.  

In Patterns of Enterprise Application Architecture I described **Value Object** as a small object such as a Money or date range object. Their key property is that they follow value semantics rather than reference semantics.  
You can usually tell them because their notion of equality isn't based on identity, instead two value objects are equal if all their fields are equal. Although all fields are equal, you don't need to compare all fields if a subset is unique - for example currency codes for currency objects are enough to test equality.  
A general heuristic is that value objects should be entirely immutable. If you want to change a value object you should replace the object with a new one and not be allowed to update the values of the value object itself - updatable value objects lead to aliasing problems.  

**Data transfer object** (DTO), formerly known as value objects or VO, is a design pattern used to transfer data between software application subsystems. DTOs are often used in conjunction with data access objects to retrieve data from a database.  
The difference between data transfer objects and business objects or **data access objects** is that a DTO does not have any behaviour except for storage and retrieval of its own data (accessors and mutators).  
In a traditional EJB architecture, DTOs serve dual purposes: first, they work around the problem that entity beans are not serializable; second, they implicitly define an assembly phase where all data to be used by the view is fetched and marshalled into the DTOs before returning control to the presentation tier.  

DTO - a class that's going to be saved/retrieved from DB (@Entity) or data that's transferred b/w layers in application.  
DAO - used to save or retrieve data from DB. usually with @Repository annotation and 'extends JpaRepository'.  


