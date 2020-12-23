# Requirements
With respect to the past interaction, we have made some significant changes because now we distinguish between more users in the system (which we ignored in the previous one to avoid complexity).
The main functionalities that we propose are:
* **Codes must have an order**: The set of codes in the order must be ordered by: drink, starters, first course, second course and dessert.
* **Order must have a set of codes**:The order must have a set of codes indicating food and drink.
* **Food can be prepared**: Checks if food can be prepared according to ingredients.
* **Search by table number**: Waiter can insert the id of the table and search the table.
* **Advance state**: Waiter can advance the state of a table
* **Statistic on average preparation time so that the table is free**: Calculation of the average preparation time so that the table is free.
* **Statistic on average time of delivery of the note**: Calculation of the average time of delivery of the note.
* **Statistic on average time to take command**: Calculation of the average time to take command.
* **Statistic on average meal preparation time**: Calculation of the average meal preparation time.
* **Saves timestamp for state**: After advancing state, save time.


# Analysis
As we said before, in this iteration we introduced new actors to the diagram such as the cook and the different types of waiters there are. In this scenario we wanted to focus on how a waiter will work on the evolution of the states of a table and how the cook will communicate to the waiter that his order is ready. 
The waiter will be able to take orders, interact with the system to update the status of the table he is serving and once the service is finished, generate statistics.
![Use Case Diagram](https://cdn.discordapp.com/attachments/770406416309157948/784804167813824532/unknown.png)

With this dynamic analysis diagram we can see the process that takes place when the waiter takes an order.
![Dynamic Analysis Interaction Diagram](https://cdn.discordapp.com/attachments/770406416309157948/784898589494738944/unknown.png)

# Design
For this phase we have decided to modify some things of the previous iteration as it was absolutely neccessary to achive the desired results. Therefore we have decided to create some new classes according to the new analysis decisions that were taken in the previous iteration. 

Main Menu, Room Head and Broker Classes has no suffered changes in this iteration and for that reasons it is the same of the previous one because they were not relevant at this point.

Manager Employee, Waiter, Table Waiter, Table, Transaction, TableDAO and TransactionDAO has now some new methods relevant with the corresponding tasks that our new Table Waiter has to deal with.

There are also some new classes that have been added to the system as they are neccessary to accomplish with the new features that the system has to provide. This classes are: Coocker, Dish, DishDAO and IngredientDAO.

Finally the Table Manager class have been deleted as it was considered not neccesary anymore.

![Design Classes Diagram](https://media.discordapp.net/attachments/770406416309157948/789816623467986964/unknown.png)

# Implementation 
At this point the classes that had been no modified at the point of view of the design, in this phase those classes have changed a little bit by adding some new method invokation, neccessary for the proper working of the system.

For the classes that has now some new features this ones had been implemented trying to keep teh code as reusable as possible and, at the same time, as easy to read as possible as well. 

For the new classes they have been created and implemented its methods following the same principles that we have stated earlier.

And obviously for the deleted classes these have been deleted of the project.

We have also to comment some details about the implementaion of some parts of teh code as they are more relevant in the way of working of the system, this considerations had been taken to simplify the interaction with the system. 

For example at the time of making an order for our system it is only possible to order one and only one dish at a time, as it was easier to control that the proccess of making an order is correct.
Something else neccessary to be mentioned now is that the number of ingredients that a dish can have had been set to 5, again, to make easier the process of controlling if the ingredients are available or not and return failure in case of there is a lack of ingredients to prepare the dish. 

And finally the orders are not saved anywhere for that reason in future iterations this ones will be generated randomly.

By making this assumptions we can accomplish the desired behavior of the system in an easier way.

# Testing
Due to the limitation of knowledge we had to postpone this phase as well as in the first iteration so we will do this as soon as possible depending on the workload during the course.

Now that we are able to perform testing we tested all the methods that we could, but once we tried the maven build, Scanner relying methods did not work at all we had to comment that test, later on we decided to use @ignore flag rather than just commenting them. We found some bugs involving a wrong query in the ingredient class, a divide by 0 error and an information lost due to the use of wrong number type on a division.

Thoose bugs will be aborded in maintenance later on. 