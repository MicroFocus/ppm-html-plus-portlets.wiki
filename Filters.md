Let's start by creating a new Filter in our PPM_USER_INFO_DS datasource. 
Go to the workbench, open the PPM_USER_INFO_DS Datasource, and add the following filter which will filter all users based on their full name:

![Datasource Filter to create](images/datasource_filter.png)

Here's the filter's SQL clause for copy & paste:
```SQL
AND UPPER(FULL_NAME) LIKE UPPER('%[P.FULL_NAME_CONTAINS]%')
```

Once the filter is added, go back to the Portlet Definition screen - a popup **"Data Source Synchronization Warning"** should indicate that a new filter has been created, just check the create Portlet Preference in the "Preference Fields" tab and save the portlet definition.

Now if you go to the Portlet preferences and enter some text in the preference ("john" in our example), you will see that only the users that have "john" in their full name are returned:

![Filtered portlet](images/portlet_with_full_name_preference_filter.png)

All the filters that are submitted to the portlet datasource are available in the `filters` object in our Javascript code. So let's add the following line at the beginning of our Javascript code:

```javascript
console.log(filters);
```

We will see the following information in the console:

```javascript
{
    "FULL_NAME_CONTAINS": [
        {
            "id": "john",
            "label": ""
        }
    ]
}
```

> Note that all filters values are stored in arrays, even when there's only one filter value returned.

Since our filter validation is a "Text 200" we only have a value in the `id`, but if our validation were a drop down list or an auto-complete validation, we would have the code value in `id` and the meaning value in `label`. 

Retrieving the filters values in Javascript is very useful because it allows us to define some new filters in the datasource that have no effect on the executed SQL, but can be retrieved by the Javascript code and have an impact on the way data is rendered or processed. 

Let's leverage this capability by defining a new filter in our datasource that will let us pick the color of the Table Header row. 

Create the following filter in the datasource, then check the portlet definition again to create the portlet preference.

![New filter for Header color](images/filter_header_color.png)

Note that the (mandatory) SQL in the filter won't have any effect on returned records even when a value is defined.

Now, let's change our javascript to modify the table header's color if the filter has a value. Add the following code at the end of the Javascript:

```javascript
// Below code is not secure - never do this in your code!
if (filters['HEADER_COLOR'] && filters['HEADER_COLOR'].length > 0) {
  container.querySelector('#ppm-users-table').rows[0].style = 'color:' + filters['HEADER_COLOR'][0].id;
}
```

And by setting any color in the newly created portlet preference, you can change the color of the Header row:

![List of users with header in different color](images/portlet_header_color_changed.png)

Note that the `filters` object can be leveraged to request data from the datasource again, but with different filters values. This is done asynchronously from the Javascript code, and won't cause the portlet contents to reload. 

To demonstrate this capability, let's add a text field to our portlet where users can enter a different filter value, as well as a button that will fetch data from the datasource with the new filter and refresh the contents of the table when clicked.

TODO