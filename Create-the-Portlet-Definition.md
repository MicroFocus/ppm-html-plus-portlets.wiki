Create a new portlet definition through menu "**Create / Administrative / Portlet Definition**", then select the HTML+ portlet at the end of the list and click "**Next**":

![Create HTML+ Portlet Definition](images/create_portlet_definition.png)

Enter a name for your portlet, some optional categories to make it easier to find, and most importantly, select the datasource we just created in the "Data Source" field (PPM_USER_INFO_DS):

![Enter Portlet definition info](images/portlet_def_creation_info.png)

> Besides organizing portlets and making them easier to find, Portlet Categories serve an important function:
> - If you want your portlet to be available on the Project Overview, you must include the "**Project Overview**" category.
> - If you want your portlet to be available on the Team Dashboard, you must include the "**Team Overview**" category.
> - If you want your portlet to be available on the Portfolio Dashboard, you must include the "**Portfolio Overview**" category.
> - If you want your portlet to be available on the Request Dashboard, you must include the "**Request Overview**" category.

Click "Next" to move on to the main page where we'll write some simple HTML/CSS/Javascript.

Write this code in the HTML box:
```html
<div class='html-plus-header'>List of PPM Users:</div>
<div class='ppm-users-list'></div>
```

Write this code in the CSS box:
```css
.html-plus-header {
  color: red;
}
``` 

Write this code in the Javascript box:
```javascript
console.log("It's working!");
``` 

Then click on "Next" and then "Finish", and you can now add your portlet to your dashboard. Check the web browser console to ensure that the Javascript gets executed.

![My first HTML+ portlet](images/first_portlet_console.png)

> You can notice a "**Display: **" drop-down list below the Portlet title that lets you switch between HTML+ view and List view. The list view will simply list all of the data returned by the main datasource and let you export it to Excel. If you do not want to remove this option from all HTML+ portlets, you can turn it off with a Feature Toggle in the Administration Console: "_Hide the drop-down-list to switch to List view on HTML+ portlets_"

Let's now look at how to [get the data returned by our datasource](Getting-Data-from-the-Datasource) and display it in the HTML+ portlet. 
