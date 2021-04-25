## Getting & Processing data from the Dashboard Datasource in Javascript

<b>data = DF.HtmlPlusUtils.utils.indexDataByColumnKey(data, metadata.columnsInfo); </b>

This makes it much simpler to manipulate data in JS code as you don’t have to access records columns by index, and don’t care the order of the columns in returned datasource.<br>
Get data from a different datasource, with no specific filter:<br>
dataProvider.getDatasourceData('SAMPLE_DATA_NUMERIC_DS', null, function(data) {<br>
  container.querySelector('#extra-ds-1').textContent = data.data.length;<br>
  console.log('SAMPLE_DATA_NUMERIC_DS:');<br>
  console.log(DF.HtmlPlusUtils.utils.indexDataByColumnKey(data.data, data.columnsInfo));<br>
});<br>
Just pass the reference code of the datasource. The second parameter (null) is the filters, and null means “no filter”. Third parameter is call back method, because all calls that retrieve data from datasource are asynchronous. 
The return data contains the data in “raw” format in data.data, and the columns information in data.columnsInfo. 
For more example about how filters should be done, keep in mind that the filters of the current portlet preferences are passed to the JS code in the “filters” variable, so you just need to change portlet preferences to have some sample filters values.

