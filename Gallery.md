# PPM HTML+ Portlets Gallery


Most of the base code used to build these examples can be found on [ObservableHQ](https://observablehq.com/@d3/gallery).

[Collapsible Tree](https://github.com/MicroFocus/ppm-html-plus-portlets/tree/master/src/collapsible%20tree)

![Collapsible Tree](../src/collapsible%20tree/CollapsibleTree.PNG")



<a href="https://github.com/MicroFocus/ppm-html-plus-portlets/tree/master/src/radial%20tree">Radial Tree</a>

<img src="src/radial%20tree/radialtree.PNG">

<a href="https://github.com/MicroFocus/ppm-html-plus-portlets/tree/master/src/zoomable%20sunburst">Zoomable Sunburst</a>

<img src="src/zoomable%20sunburst/zoomablesunburst.PNG">

<a href="https://github.com/MicroFocus/ppm-html-plus-portlets/tree/master/src/video">Video</a>

<img src="src/video/video.PNG">

<a href="https://github.com/MicroFocus/ppm-html-plus-portlets/tree/master/src/wordcloud">Word Cloud</a>
<img src="src/wordcloud/wordcloud.PNG">

<a href="https://github.com/MicroFocus/ppm-html-plus-portlets/tree/master/src/zoomable%20circle%20packing">Zoomable Circle Packing</a>
<img src="src/zoomable%20circle%20packing/circlepacking.PNG">

<a href="https://github.com/MicroFocus/ppm-html-plus-portlets/tree/master/src/gapminder">Gapminder</a>
<img src="src/gapminder/gapminder.PNG">



<b>How to attach to container and SVG</b>

code like the below :<br>
const svg = d3.create("svg")<br>
      .attr("viewBox", [0, 0, width, height]);<br>
	whould translate to :<br>
const svg = d3.select(container).append("svg")<br>
.attr("viewBox", [0, 0, width, height]);<br>	


Basically, we select the container and insert there.  This JavaScript code will be inserted as the body of a function that will receive the following parameters: container: The root <div> element of the portlet when the CSS, HTML and JavaScript code will be inserted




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

