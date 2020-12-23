# Requirements
The new requirements that we have identified for this new iteration are strongly related to the requirements of the previous iterations as for this one the new functional requirements are Prepare Bill, Pay the Bill, Set Up the Table and Release Table, as these are the final states that a Table can reach. All of them are related with the Table Waiter as he is the only in charge of doing that things with a table. Also all this changes in the state of a table have to be stored.
# Analysis
For this phase we can conclude that effectively there are as many use cases as requirements we have identified, one per functional requirement, for the Table Waiter we have indentified an obvious actor as well as the MySQL Database where we are going to store all the transactions that happened during this stages of a table. Therefore the following diagram is the result of the analysys phase.

![Use Case Diagram](https://media.discordapp.net/attachments/770406416309157948/790629746836766730/unknown.png)

For this iteration we have decided no to make the other analysis diagrams as they would have been the same as previously done in other iterations and for that reason we thought that it would be unnecessary to draw them. 
# Design
For this page we only had to develop a couple of methods, that use other auxiliary method.

We have to implement the asking for bill phase and the paying phase, corresponding to the states 7 and 8 of the tables. In the diagram below we can see only the methods and classes used in this iteration for easier trazability.



![Class Diagram](https://media.discordapp.net/attachments/770406416309157948/791347867741847562/unknown.png?width=1200&height=373)
# Implementation
In this implementation stage the workload has been small compared to same phases carried out in other iterations. Our work has been mainly focused in developing the methods getBillTables() and getPayingTables(), both from the class Table, also, we have implemented the necessary methods from the other classes in order to stablish communication between packages in a correct way.
# Testing
* For the first method: TableWaiter -> getPayingTables():Vector<Integer>
> For this test is supposed to recieve a vector of tableID for checking which tables are waiting for paying, so we see if the received vector is greater than 0 (that means it returns somthing at least).
* For the second method: TableWaiter -> getBillTablesTest():Vector<Integer>
> For this test we do the same as the previous one.

* For the second method: Table -> getBillTablesTest():Vector<Integer>
* For the second method: Table-> getBillTablesTest():Vector<Integer>
> For these two methods of the class "Table" we will do the same, because in the methods of the class "TableWaiter" they only call the instance of these methods.


