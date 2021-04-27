Let's start by creating a new Filter in our PPM_USER_INFO_DS datasource. 
Go to the workbench, open the PPM_USER_INFO_DS Datasource, and add the following filter which will filter all users based on their full name:

![Datasource Filter to create](images/datasource_filter.png)

Here's the filter SQL clause for easy copy & paste:
```SQL
AND UPPER(FULL_NAME) LIKE UPPER('%[P.FULL_NAME_CONTAINS]%')
```