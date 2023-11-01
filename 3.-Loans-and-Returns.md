For these tasks, I have set a few simple preconditions.

 - A member can have a maximum of five books on loan.
 - The standard loan period is fourteen days.
 - A fine is calculated at £1 per day overdue.

Once a fine is issued, it is added to the members' account. The fine does not increase over time.

To simulate a library system, I have coded a conceptual `LoansInterface()` class representing a user interface with the librarian. It takes BookItem() and Member() objects as arguments, scans them, and then retrieves the instances of each.

It has the following methods: 

`_has_max_loans()` - Checks the total of the member's current loans does not exceed the `Loans.MAX_LOANS` attribute

`_fine_due` - Checks if a book's loan period exceeds `Loans.LOAN_DURATION`. Calculates any fine due

`checkout_books` 

`return_books`

### Activity Diagram for Loans & Returns

<p align="center" width="100%">
     <img width="70%" src="https://github.com/N1c-C/Python-OOP-Design_Patterns-Case-Study/assets/103114303/c794f032-4164-41d4-a79a-32541cb812e3">
     <br/><strong>UML Activity Diagram of Checkout and Return Algorithms</strong>
</p>
