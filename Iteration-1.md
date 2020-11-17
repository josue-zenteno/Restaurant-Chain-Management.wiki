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
![Use Case Diagram for Iteration 1](https://cdn.discordapp.com/attachments/770406416309157948/778222997382889492/unknown.png)

![Static Analyisis Class Diagram for Iteration 1](https://cdn.discordapp.com/attachments/770406416309157948/778223129683034142/unknown.png)

![Dynamic Analysis Class Diagram for Iteration 1](https://cdn.discordapp.com/attachments/770406416309157948/778223303533133874/unknown.png)