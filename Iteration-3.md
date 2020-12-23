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
This iteration was quite short implementation wise. The only changes made were doing that the cooker removes ingredient after preparing a meal and allow him to make a forecast. 

This forecast (makeForecast) consist on getting every dish in the DB menu and then predict how many times each dish is going to be cooked (we put 10 of each dish by default), then it takes the ingredients of each dishes and creates a array with how many of each one there is.
Finally an array with ingredients and an array with how many are there of each one is sent to update the ingredients table in DB.

As auxiliar methods we created getDishes() on Dish and DishDAO and removeIngredients() and updateIngredients() on IngredientDAO.

# Testing
In this iteration we will develop the correponding testing phase for this iteration and for the first two iterations that were delayed due to the lack of knowledge about testing a system.

So for this iteration the following considerations had been taken:

As many of the methods have been tested for the previous iterations, now our job is to find out if the new methods that invoke those tested methods works as intended. Therefore in a concrete way this is what had happened during the testing phase of this iteration:

For the first method:
                   **IngredientDAO  ->  readAllNames():void**

As the method used inside of it is Broker.leer(), which was previously tested, now as the method is void we do not have to test anything. It is supposed that everything works properly.

For the second one: 
                   **IngredientDAO  ->  updateIngredients(ingredients:String[], quantity:int[]):void**

As the method used inside of it is Broker.cambiar(), which was previously tested, now as the method is void we do not have to test anything. It is supposed that everything works properly.

For the third one:
                   **IngredientDAO  ->  removeIngredients(ingredients:String[]):void**

As the methods used inside of it are Borker.leer() and Broker.cambiar(), which were previously tested, now as the method is void we do not have to test anything. It is supposed that everything works properly.

For the fourth one:
                   **DishDAO  ->  getDishes(): Dish []**

As the methods used inside of it are Borker.leer() and Dish.setIngredients(), which were previously tested, now our task is to check that the method getDishes() returns what is supossed to return, this means, an Array of the correct size and the correct data type.

For the fifth one:
                   **Dish  ->  getDishes(): Dish []**

As this method just invokes the previous one it owuld not be neccessary to test it but as we wanted to achive more percentage of coverage we decided to test it in the same way than the previous method.

For the sixth one:
                   **TableWaiter  ->  makeOrder(): Dish**

As the following methods have been already tested our task is the same, check if this method returns what is supossed to return, a Dish object, but not just that, this Dish has to be part of the menu. 
Already Tested methods: TableWaiter.getAskingTables(), TableWaiter.getAvailableIng(), TableWaiter.askForTable(), TableWaiter.askForDish(), TableWaiter.tryToMakeAnOrder(), TableWaiter.advanceState().

For the seventh one:
                   **Cooker  ->  makeForeCast():void**

As the following methods have been already tested and as this method has a void modifier, we do not have to test anything as we do not espect anything but the correct behavior of the previously mentioned methods.
Already tested methods: Dish.getDishes(), ingredientDAO.readAllIngredientsNames(), ingredientDAO.getIngredientsList(), Dish.getIngredients(), ingredientDAO.updateIngredients().

For the eighth one:
                   **Coocker  ->  prepareMeal():int**

As the following methods have been already tested we do not have to check them again, therefore we only have to check that the method works as intended, this means, returning 0 when it has succedeed and -1 when it has failed.
Already tested methods: TableWaiter.getWaitingForFoodTables(), TableWaiter.AskForTable(), ingredientDAO.removeIngredients(), TableWaiter.advanceState().

For the nineth one:
                   **ManagerEmployee  ->  prepareMeal():int**

As the method is a simple invokation of the previously tested method it is already tested.

As a conclusion of the Testing, 2 Errors have been found, both are the same one as the code of these two methods is exactly the same. These two methods are: Cooker.prepareMeal(), TableWaiter.makeOrder().

We have found that whenever the database does not have tables in the states that these two methods needs to work, they get both stucked in an infinite loop asking to select a table in an empty list, making it impossible to select a correct option.


