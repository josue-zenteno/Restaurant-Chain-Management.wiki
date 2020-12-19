# Requirements
For the third iteration we must fulfill the next requirements: 
* **Make a forecast** : every day a forecast is made, this forecast will contain the amount of each ingredient needed. Once we know the forecast of the day, the warehouse is supplied and therefore the database is updated. We will also consider drinks as ingredients.
* **Database updating**: every time a dish is prepared, the warehouse database is updated with the remaining ingredients.
* **Ingredient threshold warning**: If the reserves of an ingredient fall below a setted threshold, the database will warm the warehouse, and more ingredients will be supplied.
* **Dialy dish tracking**: We must keep track of the number of dishes of each type prepared to optimize dish forecasting.

# Analysis
This iteration only contains 3 use case, but 2 of them are done in an automatic way. Below we will explain how this process is made.
![Use Case It3](https://media.discordapp.net/attachments/770406416309157948/789933647821013022/unknown.png)

Now, using a static analysis class diagram we can explain the different elements involved in the system.
![Static Analysis It3](https://media.discordapp.net/attachments/770406416309157948/789934422618406942/unknown.png)
The next diagram explains the internal process of updating the database everytime a dish is prepared. The actors participating on this use case are the Cooker and the MySQL DB. Once the cooker logs in as a cooker he will prepare the diferent dishes that have been ordered. After a dish is prepared the connection and update into the database is made.
![Dinamic Analysis It3](https://media.discordapp.net/attachments/770406416309157948/789932886446047262/unknown.png)



# Design
At this phase we have added and modified some methods in order to make easy the implementation of this use case, also some dependencies between classes. For this iteration was not needed to create anymore classes.

For class "Cooker" we added method **prepareMeal()** and also now it have dependencies with classes **Dish** & **IngredientDAO**.
From **IngredientDAO** we added 3 methods to manage the ingredients from the Database. 
* readAllIngredientsName()
* removeIngredients()
* updateIngredients()

![Class Diagram It3](https://cdn.discordapp.com/attachments/770406416309157948/789171916787286036/unknown.png)
# Implementation
CARLOS BERNALTE & LUIS SANTIYÁN
# Testing
In this iteration we will develop the correponding testing phase for this iteration and for the first two iterations that were delayed due to the lack of knowledge about testing a system.

So for this iteration the following considerations had been taken:
