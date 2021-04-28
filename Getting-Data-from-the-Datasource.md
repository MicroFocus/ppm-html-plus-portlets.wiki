The Datasource is exposed in your Javascript code through the following objects:
- `data`: The "raw" data returned by the datasource, as an array of String arrays.
- `filters`: The datasource filters that have been passed to the datasource. They contain the portlet preferences values set by the users or defined in the portlet definition. We'll go into more details about filters in the [next step of this tutorial](Filters).
- `metadata`: Some information about the datasource and the portlet. For the datasource, the relevant properties are:
  - `columnsInfo`: Datasource column names and types (NUMBER/TEXT/CURRENCY/DATE)
  - `datasourceName`: Name of the Dashboard Datasource

Let's look more into details at the `columnsInfo` property of the `metadata` object. Let change our Portlet definition Javascript code to:

```javascript
console.log(metadata.columnsInfo);
```

This is the object that will be logged:

```javascript
[
    {
        "symbol": "NONE",
        "name": "USER_ID",
        "type": "NUMBER"
    },
    {
        "symbol": "NONE",
        "name": "USERNAME",
        "type": "TEXT"
    },
    {
        "symbol": "NONE",
        "name": "FULL_NAME",
        "type": "TEXT"
    },
    {
        "symbol": "NONE",
        "name": "EMAIL_ADDRESS",
        "type": "TEXT"
    }
]
```

You can see the 4 columns defined in our datasource. This `columnsInfo` object is very useful if your javascript code has no guarantee about the order of the columns in the datasource.


The `data` object is tedious to use as-is, because being a double-dimensional array it means that you can only access data by row number and column index, and as such it depends on the order of columns definition in the datasource. However, there is a built-in method that can turn the "raw" data returned by the datasource into a Key/Value JSon object where the key is the name of the datasource column as defined in columnsInfo.

Change your Javascript to the following code:

```javascript
console.log(data);
let easyToUseData = DF.HtmlPlusUtils.utils.indexDataByColumnKey(data, metadata.columnsInfo);
console.log(easyToUseData);
```

The "raw" data will be like that:

```javascript
[
    [
        30153,
        "pjackson",
        "Paul Jackson",
        "ppm@ppmdemo.com"
    ],
    [
        30154,
        "pjohnson",
        "Pete Johnson",
        "ppm@ppmdemo.com"
    ],
...
```

whereas the "easy to use" indexed data will look like that:

```javascript
[
    {
        "USER_ID": 30153,
        "USERNAME": "pjackson",
        "FULL_NAME": "Paul Jackson",
        "EMAIL_ADDRESS": "ppm@ppmdemo.com"
    },
    {
        "USER_ID": 30154,
        "USERNAME": "pjohnson",
        "FULL_NAME": "Pete Johnson",
        "EMAIL_ADDRESS": "ppm@ppmdemo.com"
    },
...
```

Converting the raw data into indexed data this way will have a tiny performance impact, but will make your code much easier to read and maintain, as well as much more robust to datasource modifications _- provided that column names don't change_.

Now that we know how to access the data from the datasource, let's put it to good use and display all the data returned by our datasource in an HTML table.

Replace the Javascript code with the one below:

```javascript
// Replacing raw data by property-indexed data
data = DF.HtmlPlusUtils.utils.indexDataByColumnKey(data, metadata.columnsInfo);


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
}

// Fill table with user info.
refreshTableContent(data);

```

> You'll notice that we retrieve the `<div>` element where the table HTML will be inserted using `container.querySelector('#ppm-users-list')` instead of the more traditional `document.getElementById('ppm-users-list')` . This is done so that our code keeps working even when the same Portlet definition is added multiple times to the same Dashboard page. The `container` variable refers to the "root" div of each portlet and is thus unique to each portlet instance, whereas we will end up with multiple divs with the same `id` value on the page if we include the same portlet multiple times. 

The result is an HTML table listing all the data. You'll notice that PPM "default" CSS will apply to the code rendered in the portlet, so we strongly advise you to define some classes with proper CSS defined in order to make sure that the contents of your portlets don't change in case of future PPM styling updates.

![Listing PPM Users in a table](images/first_portlet_table.png)




Now let's move on to manipulate datasources [filters](Filters) in the Javascript code.