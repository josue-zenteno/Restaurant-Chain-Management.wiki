# Requirements decision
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


# Analisis decision
As we said before, in this iteration we introduced new actors to the diagram such as the cook and the different types of waiters there are. In this scenario we wanted to focus on how a waiter will work on the evolution of the states of a table and how the cook will communicate to the waiter that his order is ready. 
The waiter will be able to take orders, interact with the system to update the status of the table he is serving and once the service is finished, generate statistics.
![Use Case Diagram](https://cdn.discordapp.com/attachments/770406416309157948/784804167813824532/unknown.png)

With this dynamic analysis diagram we can see the process that takes place when the waiter takes an order.
![Dynamic Analysis Interaction Diagram](https://cdn.discordapp.com/attachments/770406416309157948/784898589494738944/unknown.png)

# Design
TODO JOSUE ZENTENO & SERGIO SILVESTRE

# Implementation 
TODO JOSUE ZENTENO & SERGIO SILVESTRE

# Testing
Due to the limitation of knowledge we had to postpone this phase as well as in the first iteration so we will do this as soon as possible depending on the workload during the course.