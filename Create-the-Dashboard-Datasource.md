## What is a Dashboard Datasource?

If you've never created a Dashboard Datasource before, then it's just a way to retrieve data from the PPM Database. You can write a SQL Query that the Datasource will execute, and the query results will be returned. You can also add datasource "[filters](Filters)" which are extra pieces of SQL that will be added to the SQL Query "WHERE" clause when values for this filter are passed to the datasource.

You can also get data from the PPM Reporting database if you have one configured. This can improve performance of your datasource as well as avoid any performance impact on the PPM end users as this will not get data from the PPM Production Database. 

Keep in mind that a Dashboard Datasource can only read data from the PPM Database - it is impossible to modify data in the PPM Database using a Dashboard Datasource.

## A quick word about PPM Dashboard Datasources & HTML+ Portlets

Just like with any other PPM Dashboard Builder Portlet definition, you need to specify a Dashboard Datasource when creating an new HTML+ portlet definition.

This is required even if your HTML+ portlet only contains static HTML and doesn't need to retrieve any data from PPM Database.

Moreover, if the selected Datasource doesn't return any row, **the code of your HTML+ portlet will be ignored** and the portlet will instead display an error message ("_No results found_"):

![HTML+ Portlet when the main datasource doesn't return any record](images/no_results_found_portlet.png)

In order to avoid this problem, you can create a "dummy" Datasource that will always return at least one row (such as ```SELECT 1 FROM DUAL```) and select it for every HTML+ portlet that doesn't need to retrieve data from the database.
And if you need to retrieve data from the database but don't want your code to be ignored when no records are returned, select the dummy datasource as you main datasource and retrieve your "real" data using an [additional datasource](ExtraDatasources).

## Creating the Dashboard Datasource

Even if the main "Dashboard Datasource" configuration is done from the PPM workbench, you can easily create a Dashboard Datasource from the initial SQL Query in the Admin Console SQL Runner. However, this has some limitations:
- It has to be a working SQL Query, so you cannot use any token
- It will not create any Filter
- Some column or column names might be incorrectly identified
As a result, creating the dashboard datasource from the SQL Runner will save you some time but you will have to go to the workbench anyway to verify that everything was created correctly and add any tokens or filter.

Let's create a simple datasource that returns PPM users info (user ID, username, full name and email address). Go to the SQL Runner in the admin console and run the following SQL Query:

```SELECT USER_ID, USERNAME, FULL_NAME, EMAIL_ADDRESS FROM KNTA_USERS```

You can ignore the warning message if more than 1000 records are returned, this is a limitation of the SQL Runner and the created Datasource won't have this limitation.

After the query is run, click the "Create Dashboard Datasource" button on the right of the SQL area:

![Click "Create Dashbaord Datasource"](images/create_dashboard_datasource_sql_runner.png)

In the popup, make sure that "Enable Datasource" is checked, enter the name ```PPM_USER_INFO_DS``` for the datasource name, and click on the "_Create Datasource from SQL_" button.
