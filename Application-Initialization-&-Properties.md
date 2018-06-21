* Check to see if $ROSETTA_HOME exists ($ROSETTA_HOME specified in $JAVA_OPTS). 
    * If doesn't exist:
        * Create $ROSETTA_HOME
    * If does exist:
        * Proceed
* Checks to see if application.properties file exists in $ROSETTA_HOME.
    * If doesn't exist:
        * Creates default file application.properties file in $ROSETTA_HOME
        * Reads in data from application.properties and stores in Properties()
    * Reads if does exist and compares 
        * Reads in data from application.properties and stores in Properties()
* Adds Properties() to database
