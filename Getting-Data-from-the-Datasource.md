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
    [
        30155,
        "ppmsuper",
        "PPM - Super User",
        "ppm@ppmdemo.com"
    ],
        [
        30157,
        "r_functional_manager",
        "Richard Lee",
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
    {
        "USER_ID": 30155,
        "USERNAME": "ppmsuper",
        "FULL_NAME": "PPM - Super User",
        "EMAIL_ADDRESS": "ppm@ppmdemo.com"
    },
    {
        "USER_ID": 30157,
        "USERNAME": "r_functional_manager",
        "FULL_NAME": "Richard Lee",
        "EMAIL_ADDRESS": "ppm@ppmdemo.com"
    },
...
```

Converting the raw data into indexed data this way will have a tiny performance impact, but will make your code much easier to read and maintain, as well as much more robust to datasource modifications.