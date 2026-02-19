# Databases and users

## Definitions 
- **Traditional databases** are used to store and manage traditional data such as numeric or textual data
- **Nontraditional databases** are used to store and retrieve non tradtional data such as posts, tweets, pictures, etc. 

- A **database** is a collection of related data with an implicit meaning (which means that the the meaning of the data is not stated, but instead understood from the context)
- This does not mean any related data can be a database. 
    - Database must represent some part of the real life, and as changes happen in the real life, these changes must happen in the database
    - The related data must be coherent and not a random assorciation of data
    - The database must be created for some purpose. 

- A **database management system** (DBMS) is a computerizes system that allows users to create and maintain databases
    - It provides functions to define, contruct, manipulate and share databases
    - Defining meaning allows you define what type of data can be in your databases. 
    - COnstructing meaning storing the database in some storage which is managed by the DBMS
    - Manipulating: allows you to retrieve, or update the data in your database
        - **an application program** queries data by sending requests to the DBMS
    - Sharing: allowing you to share your databases so multiple users can use it. 

- To define a database, we must specify how each data **record**(one row of data) looks like by listing which **data elements**(single piece of info) it contains. 
    - Also must define the data type of those data elements
- To contruct a database, you store the database into storage systems.
    - Many databases will have some relationships amongst them. 


## Characteristics of the database approach 

- The **file processing approach**, was reduant and wasted storage space because data was stored in different files which needed different programs to manipulate these files. 

1. A database approach is **self describing** meaning it explains the stutructure of the database as well as the contraints. 
    - It explicity states the struture of the data, as well as the types of the data. 
    - This information about the data is stored in the catelog called **metadata**. 
- The DBMS uses the this catelog to learn the sturcture as well as the fromat and data type of the database to be able to access it. 
    - This allows DBMS to work with different databases, as it can change how it works by looking at the catelog. 

2. Another characteristic of a database is **program-data indenpendence**, meaning the structure of the database is stored in the DBMS catelog and not in the application program. 
    - This makes it so that if the structure of the database is changed, then only the catelog must be changed and not the application programs. 
- Also databases allows for users to define their own functions that operate on data, and the application program only needs to know how it works and not how its implemented alllowing for **abstarction**

3. Databases support many views of the data, allowing users with different persecptives to view the data with how they want to see it. 

4. Sharing of data is supported by databases as DBMS has software that suppports **concurrency control**, which makes sure when two people or programs are trying to access or write to the same data, that one is locked out. 
    - When an executing program is accessing one or more database, this is called **transaction**
    - DBMS provides 2 tools to support transactions: 
        1. Isolation which is when each transaction is iosolated from the others. 
        2. Atomicity is when all the ???

5. **Controlling Redundancey**: in file processing system, data was stored in multiple files resulting in redudant data. 
    - This made it so everytime you updates the file, you had to update all the files, more work
    - More storage space
    - And inconsisiency since when updating the data, you might update one of the files incorrectly.

- DBMS allows you to store all the data in one place, which is know as **data norminlization**. 
- SO now you dont have to search theough multiple files, this is known as **demornilization**. 

## Roles in Database enviornments

- **Database Adminstrator** is the one who oversees the use the database such as giving access to the database, controlling how and when people use the database. 
    - They are responsible for security breaches as well as slow response time 
- **Database Designers** who are responsible for identifying the data to be stored in the database, and with coming up with the strutcure of the database that pleases all different groups of people who plan to use the database. 
- **Endusers** are the ones who actually use the database to query, or update it. 
    - Casual Endusers who access the database sometimes and each time they look for different infroamtion. 
    - Naive endsures access the database constantly, using apps that make it easiy for them to access the databases
        - They dont learn the facitlies provided by the DBMS to access the database
    - Sophicated endusers who try to learn all the facilites of the DBMS so they can implement their own applciation program to access the data. 
- **Software engineering** build and design programs that satisfy user's and system's requesirements by using tools provided by DBMS. 

