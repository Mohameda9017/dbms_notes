# Chapter 2 – Database System Architecture & Data Models

- due to the amount of data needed to be stored growing, DMDS system architecture has changed from a monolthic architecture where everything is in one big system, to a **client server architecture**.
    - Where the client moduel handles application programs which provides user friendly interfaces for users to access the databases
    - The server moduel handles data storage, access, search, etc

## Data models

- One characteritics of databases is that it provides some level of **data abstraction** which hides details of data storage and organization while exposing only the essential features needed by users.
- To achieve data abstration, we use ***data models**, which explain the structure of the data base ( data types, relationships and constraits) as well as define its basic operations. 

- We can categorize data models based on the concepts they describe.
    - **High level (Conceptual) data models** describes the data of the database using concepts that are easy to understand for end users
    - **Low level (physical) data models** describe the details of how the data is stored on physical storage mediumns. 
    - In between these two is **representational data models** which provide concepts that are easy to understand as well as describing how the data is stored. 
        - Represenational data models are widely used in the form of **relational databases**
    - **Self describing data models** which include the description of the data with the data itself 

- COnceptual data models use concepts such as entities, relationships and attributes to describe the database
- An **entity** represents a real world object in the database
- An **attibute** describes the entity. 
- A **relastionship** defines an association between two or more entities

# Schema

- A **database schema** describes the description of the database. 
    - This is defined during database design and not expected to change often
- Data models have ways to display database schema through diagrams called **schema diagrams**
    - Ex a datascheme might have have the structure of the data record but not any rows. 

- **database state** is data in the database at a particualr moment in time
    - When the database is first created with no data, the database state is empty
- The point of the database schema is to make sure that **the database state is valid at all times**
    - Meaning that the database state is in a state that satisfies the structure as well as its contrsints. 
- **Schema evolution** is when the sturtcure of the database changes when you want to add new stuff to database

## 3 schema architecture 
- ![](images/2026-02-03-10-38-52.png)

- The **3 schema architecture** was used to sepearte the physical storage from the user applications.
- The first level has a internal schema which describes the physical storage structure of the database
- The second level has a conceptual schema which hides the physical storage and only shows the structure of the database
- The third level has a xternal level which only shows the database a group of users are interested in and hides all the other databases

- Only the internal level holds the data. 
- So when the user wants to query the data, it has to be send down the conceptual schema then to the internal sechema, which then queuies the data and then has to reformat it so the user can understand it and send it back up to the internal level. 
    - This takes time and its called **mapping**


## Data independence
- **Data independence** allows you to change the schema at only level without having to change the schema at the next higher one, only the mappings need to be changed
    - **Logical independence** is changing the conceptual schema to add more relastionships, contraints, et, without having to change the external schema.
    - **Physical independence** is changing the internal schema without having to change the conceuptal schema. 
- The external schema is never changed, which allows application programs to not have to change. 

## DBMS languages
- After a database has been designed and a DMBS has been chosen, you then have to define the database schemas using lanaguges
- The **Data defintion lanaguge** defines the conceptual schema
- the **view defintion language** defines the external schema
- the **storage defintion lanague** defines the internal schema

- in most modern relational data models, sdl doesnt exisit, and ddl convers both conceptual and external schema, which SQL acts as a VDL

- Once the database schemas are defines and the database becomes populated, you need a way to manipulate the data and we use **data manipulation lanaguges for that**
- There are two types of DMLs:
    - High level (nonprocedural): which sepcfies what data to retieve, not how to retrieve the data
        - As well as it can retrieve many data records at once
        - When used interactivley its called a **query lanaguge**
    - Low level (procedural): specifies how to retieve the data
        - Can one retrieve one record at a time 

- When a DML is embedded in a programming language, the programming lmaguage is known as a **host lanaguge** which the DML is known as a **sublanaguge**

## Utlities provided by DBMS
- To help the DBA maintain the database, DBMS provides utilies such as: 
    - Loading: which allows you to load data files into the database 
    - Backup: which keeps a full copy of the database
    - Reorgainzing which changes the files and access paths for better performance
    - Perforamance monitoring which allows the DBA to make changes if nessesary. 

## Overview of data models
- Relation data models which organizes data into tables
    - Each table represents an entity 
    - Each row and col represents attributes of that entity
    - Uses SQL

- Object oriented data models which organizes data into objects
    - Objects have their own methods and attributes
    - allows for encapsulation, inhertiance, etc

- Hierarchal data models oraginzes data into a tree like sturcture 
    - Each child has exactly one parent
    - Supports one-to-many relationships only

- Network data models which organize data into graphs
    - Each child can have multiple parents
    - supports many to many relationships

## Summary 
- 3 schema levels: external (views), conceptual (logical), internal (physical)
- Data stored at internal only
- Queries translate down, results translate up (mappings)
- Logical independence: conceptual changes don’t break external/apps
- Physical independence: storage changes don’t break conceptual
- SQL combines DDL + VDL + DML (storage tuning mostly separate)