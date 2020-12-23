Something important that we have to make clear is that the correponding commands to both build and generate reports with the projects are the following ones:

* mvn clean install -Dmaven.test.failure.ignore=true -Djacoco.skip
* mvn site:site

As if it is done in a different way the maven tool is not able to build the project in a good way.


As the project has been developed, the team decided not to implement a user interface and using the command line instead. This has been a source of errors during the testing and report generation phases that made us to omit some methods during the testing phase as those method uses some java characteristics that made impossible to maven to build the project. Therefore there are two possible coverages in our project, one with those methods ignored, and one with those methods used.

This is the corresponding coverage with the methods taken into account:
![Methods not ignored](https://media.discordapp.net/attachments/770406416309157948/791398124538036265/WhatsApp_Image_2020-12-23_at_13.32.18.jpeg)
This is the corresponding coverage with the methods being ignored:
![Methods ignored](https://media.discordapp.net/attachments/770406416309157948/791398146990538762/WhatsApp_Image_2020-12-23_at_13.25.58.jpeg)