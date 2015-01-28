#Definitions
$HOME is the location where they project exists on your workstation. From this location the WEB-INF, DataTables-*, css and js folders should be directly accessible.

#Configure you database settings in the application
1. Edit $HOME/WEB-INF/src/properties/app.properties
2. Set a database.user
3. Set a database.password
4. Set a database.production to the name of your production DB
5. Set a database.production.schema to the schema name for your production DB
6. Set a database.test to the name of your test DB
7. Set a database.test.schema to the schema name for your test DB
8. Save your changes
9. Delete the old database: $HOME/WEB-INF/db/*

#Creating you DB Tables
1. Edit $HOME/WEB-INF/src/scripts/db.sql
2. Add or Replace your new table(s) here
3. Start the servers: ant TestServer

4a. Start the HSQLDB GUI: 
 * a. java -cp $HOME/WEB-INF/lib/hsqldb-2.3.2/hsqldb.jar org.hsqldb.util.DatabaseManagerSwing
 * b. Provide a Setting Name of your choice
 * c. From the Type drop-down, select "HSQL Database Engine Server"
 * d. Make any necessary changes to the URL (jdbc:hsqldb:hsql://127.0.0.1:6000/dummy Where dummy is the name of your test DB)
 * e. Fill in the username and password from your $HOME/WEB-INF/src/properties/app.properties
 * f. Click OK

4b. Start the HSQLDB CLI
 * a. java -jar $HOME/WEB-INF/lib/hsqldb-2.3.2/sqltool.jar
 * b. Connect to the Test database (\j dummy dp4hsdb jdbc:hsqldb:hsql://127.0.0.1:60000/dummy Where \j=connect, dummy=user, dp4hsdb=password, jdbc:hsqldb:hsql://=Standard JDBC, 127.0.0.1=server ip, :60000=port number, dummy=test DB name)

5ab. Create your test schema & tables for production and test ($HOME/WEB-INF/src/scripts/db.sql) 

#Create the Java Bean Mapping to the DB
1. Copy org.bshouse.wsdb.beans.Contact to another class name that represents your DB table name
2. Open your new Class file in the editor of your choice
3. Change the table annotation to match your table name: @Table(name=???)
4. Change/Add Column annotations and variable names as needed @Column(name="???", nullable=true?, length=254)
5. Add the "transient" identifier to anything you do not want to converted to JSON (read hidden from the webapp)
6. Add the @Transient annotation to anything you do not want persisted in the DB
7. Update the valid() method to return any validation failure messages
8. Delete the existing getters/setters and generate some that match your new variable (NOTE: Until the Struts validation is properly overridden, Dates (and other fancy data types) should be passed as strings and pushed into the proper variables for database persistence)

Save you change and push them to GitHub so others can start work.

It is recommended that you write a simple test to verify everything is working. Something similar to the addContact() method in the ContactApiTest.java file should be sufficient to prove the DB and Java Bean are working as expected.

See the Testing section for more information on writing tests.

