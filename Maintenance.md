Looking at the PMD Results that autogenerates the report, we can clearly observe that something that we
have to improve is the code styling as we can see that the unique kind of errors that appear are those that
makes a reference of unnecessary if statements, parentheses etc...
![PMD capture](https://media.discordapp.net/attachments/770406416309157948/791390827376410674/unknown.png)

Looking at the FINDBUGS Results that was generated into the report we can observe almost the same as into
the PMD more styling errors, now with some more elegant names but it is the same situation, correcting the
way of coding.
![FINDBUGS1](https://media.discordapp.net/attachments/770406416309157948/791392005225054268/unknown.png)
![FINDBUGS2](https://media.discordapp.net/attachments/770406416309157948/791392126880972810/unknown.png)

Therefore thinking about how to develop the maintenance phase we conclude that the feasability of correcting
these kind of errors is very assumible, as we are in a "Perfective" maintenance that is not very several.

If we would have to set an specific order for correcting these bugs we think that it would be a great idea 
to be lead by the level os severity of the errors, correcting as soons as possible the errors with a High priority.

The way that we have decided to follow in order to correct these bugs is by making use of our IDEs and correcting
them as fast as possible this time writting the code in a more proper way.

The responsability of correcting the changes will lay in the people that coded the snippets of code that are causing
the problems previously mentioned. This means, that if Carlos and Luis coded some code snippet that is a source of
bugs they will be the ones that will correct them.

Therefore we will assign the correponging issues to the corresponding people, and start debugging the project.

Something else that we will have to do is a "Corrective" maintenance that we found during the testing phase and the
report generation is that the classes of each module are not corrected implemetned as they are not importing the
previous states of the class. And also we have detected some bugs that are a possible source of errors during the
execution of the problem.

These errors are commented in every Testing section of every iteration page in the wiki.