# Integrity Constraints 

- Relation models must follow some strict rules, we call this **constraints**, and these relation constriants must hold on all relation instances. 

- ![](images/2026-02-17-18-09-32.png)
- A relational database schema is a set of relational schemes + intergerity constraints. 

- ![](images/2026-02-17-18-10-45.png)
    - A **relational database state** is the set of all tuples in all the relations. 
- A relational database state is **valid** if it satisfies all constraints and if it doesnt then the state is invalid. 


## Domain constraints 
- **Domain constraint** says that all the values must be atomic and value of each attribute must come from its domain. 

## Key constraint 
- A super key is a set of attributes that can uniquely identify a tuple in the relation set. 
- A **key** is a superkey that is minimal.
    - Meaning removing an attribute, makes it not a superkey anymore. 

- A relation can have multiple keys, these keys are called **candidate keys**. 
- WHen you have many keys, you choose ONE key to be your primary key. 
- A primary key cannot have a null value. 
- **Primary keys are underlines the relational schemas**

- So the **key constraint** says no tuples can have the same value for a key. 


- A proper superset of a super key is a super key 
- A proper superset of an key is a superkey --> true 
- A proper subset of a superkey is a superkey --> maybe 
- A proper subset of a superkey is a key --> maybe 
- A proper subset of a key is a superkey --> No
- A proper subset of a superkey is a key --> No

## Entity inetgreity
- **Entity integrity constraint** says that a no primary key value can be NULL


## Referential integrity

- A **foreign key** is an attribute in one table that refers to a primary key 
    - The attributes of the foreign key must have the same domain as the primary key 
    - **Every FK value either matches an existing primary key value or is NULL.**

- We need foreign keys to connect tables and enforce valid relationships. 


## OPerations on databases

- There are two main operations we can do on databases.
    1. Query operation, which allows us to use relation algebra to retrieve data and does not change the data
    2. Update operation changes the database state. 

- Update operations are dangerous because it can violate any one of the integreity constraints. 
    - And if it does violate any of the constraints, then it must be rejected
- We have three main update operations: 
    1. Insert
    2. DELETE
    3. MODIFY

# INSERT
- AN insert operation allows you to add a new tuple into the relation. 
- But it can violate any one of the 4 constraints: 
    1. Domain constraint: If you insert a tuple with attribute values not in the domain then it will be rejected. 
    2. Key constraint: can occur if you insert a tuple with the a primary key value that already exists in the relation.
    3. Entity integrity constraint: can occur if you insert a tuple with a null value in the primary key. 
    4. Referential integrity constraint can occur if you insert a tuple with a foreigen key value is not null and does not match with any primary key value.  

- Insert violations are often rejected, but sometimes, it may ask to fix it. 
- SOmetimes fixing a constraint might cause another constraint, this is known as **cascading**

# DELETE
- The Delete operation allows you to delete tuples from the relation. 
- It can violate only one of the constraint which is the referential inetgreity constraint. 
    - This can happen if you delete a tuple with a primary key value that matches with a foriegn key, then now that foregien key value will not have a match, hence a referential integrity constraint. 

- Hint when you look at a relation database schema, if you have arrows pointing to a key, and you delete a a value into that key, then it violates a refrential intgreity contraint. 