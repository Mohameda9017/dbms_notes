
## Conceptual modeling

- **conceptual data model** provides concepts for descirbibg the structure of the database. 
- **COnceptual schema** hides the physical implementation and only describes the structure of the database
- **Conceptual modeling** is the process of creating a conceptual schema by using a conceptual data model. 
    - Bascially making a schema that descirbes the structure of a database by using concepts from the conceptual data model

- ![](images/2026-02-03-12-21-39.png)
    - This shows the process of designing a database
    - FIrst you star off at the real world you are trying to use to make the database
    - Then comes **Requirements Collection & Analysis**: its when you ask what data we need and what operations will the users perform. 
    - Then comes **COnceptual design** which this chapter will focus on. 
        - Its when you use a conceptual data model to create a conceptual schema. 
        - **It explains what the data means**

- The ER model provides the modeling concepts, while the conceptual schema is the specific database design expressed using those ER concepts.

## Entities and attributes
- An entity models a thing or object in real life
- An attribute descibes the entities.
- The attribute values are the data that is stored in the databases

- **Composite attributes** can be divided into smaller subparts which represent more basic attributes
    - Ex. an attribute such as address can be subdivded in street, zipcode, etc
- **Simple Attributes** cannot be divded into many smaller attributes

- **single valued attributes** have only one attribute value for an attribute 
    - Age just has one value
- **Multi valued attributes** can have a set of values for an attribute
    - Colors describing a car entity can have multiple values if the car is multi colored
    - You can set the upper and lower bound for the attributes if its a multi value attribute. 

- **derived attributes** are attributes that can be derived from another related attribute
    - Ex. if we had a AGE and DOB attribute then we can find the age by using todays date and DOB. 
    - DOB would be a **stored attribute** which means it cannot be derived

- A **Null value** is used when the value of the attribute is unkown or not applicable 

- **Complex attributes** are attributes that nest compostite attributes within multivalues attributes
    - ```python
        PreviousDegrees = {
        (Hunter, 2022, BS, CS),
        (NJIT, 2024, MS, AI)
        }
    - Note how perviousdegress is a multivalued attribute but it also consists of compostite attributes

## Entity sets, value sets, and entity types
- **Entity type** is a set of entities that share the same attributes
    - Think of it as a blueprint 
    - STUDENT(StudentID, Name, Major) is a entity type 
- An entity is one object with specified attributes
    - (123, "Alice", "CS")

- **Entity set** is a collection of all entities of a given entity type that exist in the database at a particular point in time.

- ![](images/2026-02-03-13-37-36.png)
    - An entity type is enclosed in a rectangular box
    - The attributes of an entity are connected to the entity type using lines and are enclosed in an oval
    - COmpositie attributes branch of attributes
    - **Multivalues attributes are enclosed in double ovals**

- **Key attributes** are attributes that have unique values for each entity in the entity set. 
    - FOr a person entity type, a key attribute can be SSN since no two entities can have the same SSN. 
    - Allows us to identify each entity uniquely

- But sometimes, an entity doesnt have a single key attribute so it can join together multiple attributes which combined can be a key attribute. 
    - When combined this is called a **compositie key**
    - A composite key must be minimal meaning removing one of the key makes it not a key attribute anymore. 

- A **weak entity type** has no key that unqiuely identifies an entity in an entity set. 


## Relationships

- A **relationship** exists whenever an attribute of one entity type refers to another entity type. 
- A **relationship type** defines the relationship between the entities
    - If we have student and course as entities, ENROLLS_IN would be a relationship type
- While a **relationship set** is the collection of relationship instances that associate specific entities.
    - (Alice, CS101)
    - (Bob, CS101)
    - (Alice, MATH201)
- A **relaitionship instance** is one specific connection between the entities.
    - (Alice, CS101)
    - **a relationship instance assosicates one entity to another**

- ![](images/2026-02-03-15-17-14.png)
    - The WORKS_FOR is the relationship set, and each relationshup instance assocaites one employee to one departement entity. 

- **In ER models, relationships are drawn with diamond shaped boxes**

- The **degree of a relationship** is the number of entities a relationship instance assosciates. 
    - If its two, then its called a binary relationship
    - 3 = ternary relationship

- A **role name** tells you what part an entity plays in a relationship.
    - ROle names are not manadatory **UNLESS** the realtionship is between the same entity type. 
- A **recursive relationship** is when one entity type relates to itself
    - and the entity plays two or more roles
- ![](images/2026-02-03-15-40-51.png)
    - Here employee is realted to itself but its playing two different roles: supervisor and a supervisee. 

## Constraints 

- **Constraints** limits the possible combinations of entities that can participate in the relationship set.
    - in other words it limits the number of relationship instances in the relationship set

- Two main types of binary relationship constraints are: 
    1. **Cardinality ratio**: specifies **the maximum** number of relationship instances an entity can participate in. 
        - ![](images/2026-02-03-15-17-14.png)
            - The works_for relationship between DEPARTMENT:EMPLOYEE can be describes as one to many relationship
            - Meaning one deperatement can have many employees, **so near employees you put N**
            - While One employee works for at most one department, so **near departments you put 1**
        - ![](images/2026-02-03-16-06-03.png)
            - This is a 1:1 between EMPLOYEE:DEPARTMENT
            - This means a employee can manage at most 1 depertament and a department can have at most 1 manager
        - ![](images/2026-02-03-16-10-10.png)
            - This is an exmaple of an M:N relationship between EMPLOYEE:PROJECT   
            - It means an employee can work on many projects and a project can be worked on my many employees
            - M:N ratio means **no constraint is imposed on the relationship type.**
    2. **Participation**: Specifies the minimum number of relaitionships an entity must have 
        1. **Total participation**: every entity must participate in the relationship at least once. 
            - NOtation **double line from entity type to relationship**
        2. **Partial participation**: Some entities participate, but not all
            - Notation **single line**

- **Cardinality ratio specifies the maximum number of relationship instances an entity can participate in, while participation constraint specifies the minimum number of relationship instances required.**

- Just like how entity types have attributes, relationships can also have attributes

## Weak entity

- A **Weak entity** doesnt have a key attribute. 
- So what happens is **every weak entity must be related to a strong entity**. 
- Then the weak entity uses the key of the strong entity as well as the weak entity's **partial key** to unquiely identify the weak entity
    - A partial key is an attribute (or set of attributes) that uniquely identifies a weak entity among those related to the same owner entity, but not globally.
- **A weak entity must always have total participation because without the owner entity, it cannot be unquiely identified**. 

## Design choices for ER diagrams
- Nouns are most likely to be entities
- While verbs tend to be relatioship types

- Once you design a data model, it should be refined, and some refinements include: 
    - If an attribute of an entity type is in reference to another entity, you should form a relationship between the entites and remove the attribute
    - An attribute that exists in many entity types, should become a entity. 
    - Inversely if a entity has one attribite and related to one entity then that entity can become an attribute

## Min max notation
- You can use the notations for cardinality ratio and participation constraints, or you can use the min max notaion. 
- so `(min,max)` means each entity must particiapate in at least `min` and at most `max` relationship instances. 
    - 0 ≤ min ≤ max
    - max ≥ 1
- One of the strengths of using min max notation, you can specifcy constraints like: 
    - At least 2 
    - exactly 6 
    - etc

## Ternary relationships
- **ternary relationships** associates 3 entities with one another. 
- ![](images/2026-02-04-18-10-02.png)
    - A supplier s supplies a part p to project j
    - (s,p,j)
    - **if you have a nary relationship, that relationship will have n edges**
- ![](images/2026-02-04-18-11-06.png)
    - Important to note that a ternary relationship cannot be modled by 3 binary relationship. 
    - Becuase this doesnt capture the full meaning of (s,p,j)
    - Doesnt tell you what part supplier s supplies to project j 

- ![](images/2026-02-04-18-13-33.png)
    - If only binary relationships are allowed, you model the ternary relationship as a weak entity, being related to all of the 3 entities. 
    
