Debugging Javascript code of an HTML+ portlet cannot be done by viewing the page resource files and putting a breakpoint. The reason is that PPM portlets are loaded asynchronously and their content is interpreted on-the-fly. As a result, you can use a browser debug tools to inspect the DOM structure of your HTML+ portlet contents, but you will not be able to view the contents source files and put breakpoints in it.

The trick is to edit your portlet definition and put the following line wherever you want the code to break:

```javascript
debugger;
```

This will cause your code to pause if the dev tools of your browser is opened, and you will be able to view your code and do step-by-step debugging.

It can be tedious to put your break points by editing the JS code of your portlet definition, but the "quicksave" button on the Portlet definition screen makes this a bit easier. As a reminder, you can just press "CTRL+S" while on the HTML+ portlet definition to trigger Quick Save. 

To close this tutorial, let's check a few points about [making REST calls from your HTML+ portlet](Making-REST-calls-from-your-portlet). This is a great way to create HTML+ portlets that are not just for viewing data, but also for modifying it.