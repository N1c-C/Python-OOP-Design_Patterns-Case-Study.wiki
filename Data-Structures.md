# Data structures
The `Member()`,  `BookItem()`, `LoanItem()`, ` ReservationItem()` and  `Date()` classes can all have their attributes stored as suitable instance variables, within the object. For compatibility with csv files provided, they are all strings The four aggregators:-

 - Membership() – a collection of all members
 - Library() – the catalogue of all books
 - Loans() – holds the history of all loans made
 - Reservations() – stores current reservations

Can all be implemented as a list, but the better choice is a dictionary. With the keys being the unique book or member ids (Or a combination of both). The values are the object they reference. For example, the Library() structure is:

`{ book.uid : the instance of Book() with the book.uid}`

In the case of reservations, more than one person may want to reserve it. In this case, the value is a list of instances.

`{book.uid : [ Reservation 1, Reservation 2, ……]}`

The loans also follow this format. A member may borrow a book more than once. To avoid overwriting previous loans, these need to be stored in a list also. The key is a compound of the book and member uids.

`{book.uid-member.uid : [loan 1, loan2 , loan3]}`

This then takes advantage of Python’s efficient dictionary search algorithm.
The dictionary, in each case, is a class attribute with the same name so that they can inherit methods from the base class.
The `Subject()` object needs to iterate through the observers that subscribe to it, so a list is adequate. However, suppose the list was a value of a key representing an event in a dictionary. In that case, it is possible to have the observers subscribing to just the events they are interested in rather than all of them. So, the internal storage of the Subject() class is also a dictionary.

The Singleton class can also benefit from a dictionary for internal storage since each single instance of an Aggregator() child class needs to be stored separately. So the class is the key, and the instance is the value.

`{class : a single instance of the class}`