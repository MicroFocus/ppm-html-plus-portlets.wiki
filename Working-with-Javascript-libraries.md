There are different reasons on why you may want to use javascript libraries in your HTML+ portlet:

1. The size of your Javascript code in HTML+ portlet defintion is so large that it becomes impractical to edit it in the built-in code editor. By moving large chunks of the code to some javascript files, you make it easier to maintain. 

2. You always end up using the same pieces of routine code in your HTML+ portlet. So it makes sense turning them into javascript libs that you can include in your HTML+ portlets instead of copying the JS code. Moreover, if you make code changes your javascript library files, you won't need to change your portlet definition JS code. 

3. You want to leverage some third party Javascript libraries such as [d3.js](https://d3js.org/) or [Apache eCharts](http://echarts.apache.org/en/index.html).

> Keep in mind that any Javascript library that you include or reference in your HTML+ code will not be included when you'll export the portlet definition. Only the HTML/CSS/Javascript code you enter in the code editors will be included. So you will have to keep track of the extra JS files to include with each HTML+ portlet definition manually.

> Everything we mention about third party or custom javascript libraries here also apply to other static resources that may be used by your HTML+ portlet like images or CSS files. 

### Using a javascript library in your HTML+ portlet

First, make sure that the Javascript file is available on the PPM Server. It's up to you to decide where you will put your extra JS files, but it's strongly advised to create your own custom subfolder somewhere under <SERVER_HOME>/deploy/itg.war/js/. 

Once the file is available, you can include it in the HTML code section of your HTML+ portlet:

```html
<script src='/itg/js/html_plus_tutorial/myCustomLibrary.js'></script>
```

As usual, keep in mind that this JS file will be included in the page as many times as the portlet is added to the page - so possibly more than once. You need to ensure that your JS code in these JS files won't break if it's included in a page more than once. Same constraint applies to any third party library you may use.

Regarding usage of third party javascript libraries, you may be tempted to leverage some of the existing js libraries already available on PPM Server. However, we would advise against this, as these built-in files are always subject to change upon upgrade and should not be used by custom code. You should include your specific versions for all third party libraries required by your HTML+ portlets. 

> You might be tempted to use jQuery in your javascript code by directly accessing the jQuery variable - however, this will only work if your HTML+ portlet is displayed on the "normal" PPM Dashboard: the jQuery variable is not available on the new Dashboards (Portfolio, Request, Team, etc.) and your code will fail unless you explicitely include the jQuery library js file in the HTML code.

Also, keep in mind that there's always a risk of having some of your third party or custom Javascript libraries conflict with PPM Built-in libraries in future versions, or with JS libraries from other HTML+ portlets. 

The next step of this tutorial is maybe the most important one: [How to debug your Javascript code?](Debugging-your-Javascript-code)
