## What is a Dashboard Datasource?

If you've never created a Dashboard Datasource before, then it's just a way to retrieve data from the PPM Database. You can write a SQL Query that the Datasource will execute, and the query results will be returned. You can also add datasource "[filters](Filters)" which are extra pieces of SQL that will be added to the SQL Query "WHERE" clause when values for this filter are passed to the datasource.

Just keep in mind that a Dashboard Datasource can only read data from the PPM Database - it is impossible to modify data in the PPM Database using a Dashboard Datasource.

## A quick word about PPM Dashboard Datasources & HTML+ Portlets

Just like with any other PPM Dashboard Builder Portlet definition, you need to specify a Dashboard Datasource when creating an new HTML+ portlet definition.

This is required even if your HTML+ portlet only contains static HTML and doesn't need to retrieve any data from PPM Database.

Moreover, if the selected Datasource doesn't return any row, **the code of your HTML+ portlet will be ignored** and the portlet will instead display an error message ("_No results found_"):

![HTML+ Portlet when the main datasource doesn't return any record](images/no_results_found_portlet.png)

In order to avoid this problem, you can create a "dummy" Datasource that will always return at least one row (such as ```SELECT 1 FROM DUAL```) and select it for every HTML+ portlet that doesn't need to retrieve data from the database.
And if you need to retrieve data from the database but don't want your code to be ignored when no records are returned, select the dummy datasource as you main datasource and retrieve your "real" data using an [additional datasource](ExtraDatasources).

## Creating the Dashboard Datasource

In order to create your Dashboard 