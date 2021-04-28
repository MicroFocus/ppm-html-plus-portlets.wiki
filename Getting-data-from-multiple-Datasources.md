## How to get data from multiple Datasources
Get data from default datasource but with different Filters:<br>
let customFilter = {"PROGRAM_NAME": [{"id":30120}]};<br>
dataProvider.getData(customFilter, function(data) {<br>
  container.querySelector('#default-modified-filters-ds').textContent = data.data.length;<br>
  console.log('Default Datasource with modified filters:');<br>
  console.log(DF.HtmlPlusUtils.utils.indexDataByColumnKey(data.data, data.columnsInfo));<br>
});<br>
	<br>
Note the new built-in method DF.HtmlPlusUtils.utils.indexDataByColumnKey(data, columnsInfo) which will turn the data from the “raw” datasource format (Array of Array of String or numbers) into a JSON structure where the column name is used as a key for each record.