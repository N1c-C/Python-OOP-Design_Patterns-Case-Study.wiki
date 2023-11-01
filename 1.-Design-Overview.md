# Design Overview

The case study is an example of a simple entity-relationship (ER) [[1]](#References). Books and members are clear ‘things’ or single entities. They both have a unique id used as a primary key and belong to an entity set. A member is part of the library membership, whilst a book is part of the library catalogue. The tasks, borrowing a book, reserving a book or becoming a member are relationships with those entity sets. 

<br/>
<p align="center" width="100%">
    <img width="70%" src="https://github.com/N1c-C/Python-OOP-Design_Patterns-Case-Study/assets/103114303/03f5a5f5-5adc-40f0-9586-1abc58065464">
  <br/><strong>Entity-Relationship Model of Case Study</strong>
</p>
<br/>

### Key Design Points

* The Membership, Library, Loans and Reservation classes are aggregators. A class of object that is composed of another but either can exist independently. Whilst they have subtle differences; they are essentially a list or dictionary of objects. This behaviour is abstracted into an `Aggregator()`. Appropriate method overloading and polymorphism are used to cope with the subtle differences.

* Since there can be several libraries on a network the Library class a Singleton [[2]](#References) class is defined which can be inherited to limit a single instance of each of the Libraries.

* The requirement to read CSV and read/write JSON files are encapsulated into Mix-in objects that can be inherited when required

* Excel date format has been used (The number of days since 1/1/1900). Introducing a date class that calculates and stores a single date in the correct format provides good encapsulation. If a different date standard is needed in the future, only the class need to be re-coded.

* The Observer pattern is used for notifications so Observer and Subject classes are provided for the members, reservations and fines.

## Class Diagram
<br/>
<p align="center" width="100%">
    <img width="70%" src="https://github.com/N1c-C/Python-OOP-Design_Patterns-Case-Study/assets/103114303/3efac2b5-03df-4391-9fb5-d604cd21bf3c">
  <br/><strong>UML Class diagram</strong>
</p>
<br/>

### References

[1]        Peter Pin-Shan Chen. 1976. The entity-relationship model—toward a unified view of data. ACM Trans. Database Syst. 1, 1 (March 1976), 9–36. https://doi.org/10.1145/320434.320440<br/><br/>
[2]        E. Gamma, Design patterns : elements of reusable object-oriented software. Addison-Wesley 1995. ISBN: 0-201-63361-2