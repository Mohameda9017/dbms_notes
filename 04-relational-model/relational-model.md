# Relational model

- **Relational model** is a way to oraginize data using tables, and connectes to other tables using keys. 
- A relation is a set of tuples, and think of tuples as just rows in the table. 
    - Each tuple represents an enitiy in the real world. 
    - But also a **realtion is a set** meaning no duplicates. 

- The attribute would be the coloumn header. 
- the **domain** is set of allowed values for a attribute. 

- **A relational schema** is defined by the relation name and a set of attributes. 
    - R(A1, A2, … , An)
    - Here `R` would be the relationship name
    - `A1` would be the attribute name
    - dom(A1) defines the domain of the attribute `A1`. 
- The degree of a relation, **is the number of attrubites the relation has**

- A relational schema lays out the strucuture. 
- While a **relation** is a set of tuples that follows the structure and each tuple contain values that are in the domain. 
- Each tuple is **ordered** meaning the position of each value in the tuple coressponds to a specific attribute. 

- **Relation Intension** is the schema, structure and defintion. 
    - STUDENT(Name, Ssn, Age, Gpa)
- While **relation extension** is the set of tuples, or the acutal data. 

## Connecting to set theory 
- We can connect what a relation is to set theory. 
- A **relation is a subset of the cartsian product of all the domains that define R.**
    - ![](images/2026-02-17-14-28-13.png)
- The cartiesan product is the set of all the possible combinations, but our relation will prolly only have some of them. 

## Characteristics of relations 
- As we can see, relational tables look exactly like files, but they are not the same 

1. The tuples in a relation set are not ordered. 
    - Meaning if the tuples are the exact same but just reordered then its the same relation 

2. But the values in the tuples are ordered. 

3. **First normal form** all the values in the tuples must be atomic. 
    - ![](images/2026-02-17-14-46-39.png)

4. A undefined or unknown attribute value can be defined as **Null**
    - Null != Null

5. EVerything becomes a relation..
    - Exmaple entities are relations
    - Relationships are also relations 

6. Relational models assume only the facts stored in the database is ture, everything else is false



