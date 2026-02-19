# Enhanced ER Models

- As we started deisgning many comlpex applications, ER models couldnt capture all the real world complexities. 
- So we moved on to something that would which are **EER** models. 
    - These models model data properities more percisly and represent complex contraints. 

## EER Concepts
- EER models include all the concepts of the ER models plus more

- An entity might has a meaningful subtype, we called these **subclasses**
    - The general entity is called a **superclass**
- **EVery entity in the subclass must also belong to the superclass**

- **Every subclass entity must be a superclass entity, but not every superclass entity must be a subclass entity.**
- ![](images/2026-02-07-17-06-54.png)
    - EVery assitant entity is a supervisor entity but not every supervisor entity is a assistant entity. 

- A subclass can inherhit all the attributes and relationhips of the superclass entity because it represents the same real life entity.
- But also a subclass entity can have its own attributes and relationships, so with its **own attributes/relationships and inherhited ones**, it can be an **entity type in its own right**. 
    - This allows you to add relationships directly to the subclass. 

## Specialization and Generalization 

- **Specialization** is the process of taking an enity (superclass) and defining a set subclasses based on some charateristic. 
    -  For example, the set of subclasses {SECRETARY,ENGINEER, TECHNICIAN} is a specialization of the superclass EMPLOYEE that distinguishes among employee entities based on the job type of each employee.
    - We may have several specializations of the same entity type based on different distinguishing characteristics. 
    - For example, another specialization of the EMPLOYEE entity type may yield the set of subclasses {SALARIED_EMPLOYEE, HOURLY_EMPLOYEE}; this specialization distinguishes among employees based on the method of pay.

- ![](images/2026-02-07-17-22-47.png)
    - The subclasses that define a specialization on a superclass is draw by attaching lines to a circle (deifnes specialiation) and a line from that circle to the superclass
    - The subset symbol denotes the direction of this relationship.
        - Teachnician enities are a subset of employee entities
    
    