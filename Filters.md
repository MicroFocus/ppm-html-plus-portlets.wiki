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
if (filters['HEADER_COLOR'] && filters['HEADER_COLOR'].length > 0) {
  container.querySelector('#ppm-users-table').rows[0].style = 'color:' + filters['HEADER_COLOR'][0].id;
}
```

And by setting any color in the newly created portlet preference, you can change the color of the Header row:

![List of users with header in different color](images/portlet_header_color_changed.png)

Note that the `filters` object can be leveraged to request data from the datasource again, but with different filters values. This is done asynchronously from the Javascript code, and won't cause the portlet contents to reload. 

To demonstrate this capability, let's add a text field to our portlet where users can enter a different filter value, as well as a button that will fetch data from the datasource with the new filter and refresh the contents of the table when clicked.

First, update the HTML Code to this:

```html
<div>User Full name contains: <input id="fullname-filter-input" type="text"/>
  <button id="fullname-filter-button">Click to refresh Users</button></div>
<div class="html-plus-header">List of PPM Users:</div>
<div id="ppm-users-list"></div>
```

Then update the Javascript code to this:

```javascript
// Replacing raw data by property-indexed data
data = DF.HtmlPlusUtils.utils.indexDataByColumnKey(data, metadata.columnsInfo);

// Inserting filter value in input field
if (filters['FULL_NAME_CONTAINS'] && filters['FULL_NAME_CONTAINS'].length > 0) {
  container.querySelector('#fullname-filter-input').value = filters['FULL_NAME_CONTAINS'][0].id;
}


let refreshTableContent = function(userInfoData) {
  
  // Creating table and headers
  container.querySelector('#ppm-users-list').innerHTML = '<table id="ppm-users-table"><tr>'
  +'<th>User ID</th>'
  +'<th>User ID</th>'
  +'<th>User ID</th>'
  +'<th>User ID</th>'
  +'</tr></table>';
  
  userInfoData.forEach(function(row) {
    let rowTr = document.createElement('tr');

    let userId = document.createElement('td');
    userId.appendChild(document.createTextNode(row.USER_ID));
    rowTr.appendChild(userId);

    let username = document.createElement('td');
    username.appendChild(document.createTextNode(row.USERNAME));
    rowTr.appendChild(username);

    let fullName = document.createElement('td');
    fullName.appendChild(document.createTextNode(row.FULL_NAME));
    rowTr.appendChild(fullName);

    let email= document.createElement('td');
    email.appendChild(document.createTextNode(row.EMAIL_ADDRESS));
    rowTr.appendChild(email);

    container.querySelector('#ppm-users-table').appendChild(rowTr);
  });
  
  // Change color of table header
  if (filters['HEADER_COLOR'] && filters['HEADER_COLOR'].length > 0) {
    container.querySelector('#ppm-users-table').rows[0].style = 'color:' + filters['HEADER_COLOR'][0].id;
  }
}

// Define the logic that will be called when pressing the button.
container.querySelector('#fullname-filter-button').onclick = function() {
  
  // First we update the filters object with the value from the input box.
  if (container.querySelector('#fullname-filter-input').value) {
    filters['FULL_NAME_CONTAINS'] = [{'id': container.querySelector('#fullname-filter-input').value}];
  } else {
    filters['FULL_NAME_CONTAINS'] = [];
  }
  
  // Then we retrieve data from datasource again with updated filter.
  dataProvider.getData(filters, function(newData) {
    console.log(newData);
    let indexedNewData = DF.HtmlPlusUtils.utils.indexDataByColumnKey(newData.data, newData.columnsInfo);
    refreshTableContent(indexedNewData);
  });
}

// Fill table with user info.
refreshTableContent(data);

```

There are a few important things to note in this code:
- The built-in object `dataProvider` has a method `getData` that lets you retrieve data from the datasource whenever you want, with different filters than the ones set in the Portlet Preferences. If you don't pass the "filters" object, it will use the portlet preferences filters.
- The object passed to the callback function when calling `dataProvider.getData()` has two properties: 
  - `data`: the raw data returned by the datasource
  - `columnsInfo`: information on the columns of the returned data, similar to what is available in metadata.columnsInfo. Just like in this code example, you can use this to turn the raw data into column-indexed properties data.
- We haven't declared a method name in the "onclick" attribute of the HTML `<button>`, because the javascript code is runinng in its own scope and we do not want to declare a global javascript function - it would cause issues if the same HTML+ portlet definition is added more than once to a Dashboard Page. When working on an HTML+ portlet, it's a good practice to always have a test page with 2 or more instances of the portlet to make sure that everything works fine.


Now that we're familiar with how to get data from the Portlet definition main datasource, let's spice things up a bit and [get data from multiple datasources](Getting-data-from-multiple-Datasources) in our portlet. 
