# Requirements decision
For iteration 1, the first use of case we are going to implement, we were looking to minimize the minimum of changes in the future with respect to the integration of the remaining use cases and its complexity.
At first we were thinking of distinguishing between room head and waiter, but to simplify the problem we will only use a single actor(user) that will interact with the application.

The main functionalities that we propose are:
* **Three turns screen:** Non functionall requirement that states that in the principal screen must appear the three different kinds of booking depending on the turn.
* **Setup of tables**: Non functional requirement that states a concrete number of possible tables to book per turn.
* **Cancel booking**: If the customer is delayed for at least 20 min, he will lose his booking
* **Store transictions**: Functional requirement that states that we have to store all the information relative to a Booking.
* **Time for state table**: Meassure the time a table in on a different state.

# Analisis decision
In this iteration we are focused only in a small part of the general use case diagram. In a more concrete way we are talking about the 'Book table' use case, so at this point we can specify with more detail how the use case works.
First of all we can easily recognise the Actors that are realted with this use case, which are: Room Head, MYSQLDataBase and only one specific role of waiter. We have recognised these roles as they are the ones mainly related with the work flow that exists in a common sceneario of the use case. 
Room head can change the state of a table from free to booked, as he is in charge of attending calls to books tables.
The Table waiter is in charge of update the states of a tables as the clients make orders and pay, so for that reason he can update the state of a table and store all this transactions as stated in the Statement.

![Use Case Diagram for Iteration 1](https://media.discordapp.net/attachments/770406416309157948/782926564076945429/unknown.png)

Here by using the static analysis class diagram we can especify which are the elements that take part in our system.
![Static Analyisis Class Diagram for Iteration 1](https://cdn.discordapp.com/attachments/770406416309157948/778223129683034142/unknown.png)

And finally with the dynamic analysis class diagram we can show in a better way how the system works when we talk about booking a table. Something that we want to clarify is the fact that a waiter can change the state of a table several times, and that is not clearly shown in the diagram.
 
![Dynamic Analysis Class Diagram for Iteration 1](https://media.discordapp.net/attachments/770406416309157948/782926975005753394/unknown.png)

# Design
We had troubles with the understanding of the project, so this heavily affected the design part and caused a big delay in the initial calendary that we had proposed. We made an state machine and a class diagram for the design.
State machine diagram:

TODO LUIS SANTIYÁN & JUAN TOMAS ARAQUE & ANGEL GARCÍA
![State Machine Diagram for Iteration 1](https://cdn.discordapp.com/attachments/770406416309157948/780832816107618384/unknown.png)
Class diagram:

![Class Diagram for Iteration 1](https://cdn.discordapp.com/attachments/770406416309157948/780832743868596264/unknown.pngg?width=1443&height=610)

# Implementation 
The implementation of the iteration 1 is mainly focused on the booking of tables by the Room Head and the storage of the different times when a table changes state in a remote MySQL database. As this stage is the basis of the following implementation phases, our goal has been to facilitate all future work by developing good Software Engineering techniques as integration of design patterns, by using Manager classes, the implementation of the DAO Pattern and the use of the Singleton Pattern in order to establish connection with the MySQL database, also the Maven structure with all his modules has been created.

Decisions adopted:
We have decided to use a console-based gui to avoid unnecessary delay between iterations as it is much simpler and the project does not require a difficult-to-understand-based GUI.
The time of every Transaction will be simulated by using a random integer generator, every state will be changed by his respective employee, and will have a maximum and minimum time so that everything works as intended.

# Testing
Due to our limited knowledge in this phase, we have decided to postpone it and will be carried out when we consider convenient in relation to the project workload.

