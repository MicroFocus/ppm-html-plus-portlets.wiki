Something doesn't work? You don't want to read the whole Tutorial? You're in the right place, the solution might be listed below!

1. **_Watch out for main datasources that return no records_** - If you have an empty main data source, the js and html in your html+ portlet will not be entered (executed/rendered).  
If you expect the main data source to be empty and you need to render something. 
A "good practice"  is to create a dummy DS that returns "1" and always use it as the main datasource, then use an extra data source in your code.

2. **_Development mode vs. Production mode_** - PPM starts by default in Production mode. 
When the server is in PRODUCTION mode, HTML+ portlet definitions are in read-only, so you can only import portlet definitions using kMigratorImport.sh, not edit portlet definition. 
If you develop HTML + Portlets you will need to do it in a development instance. 
Please see the following instructions: [Enabling Development mode](https://admhelp.microfocus.com/ppm/en/latest/Help/Content/SA/InstallAdmin/enable-development-mode.htm)

**Windows :** JVM Option with this parameter in server.conf: 

com.kintana.core.server.JVM_OPTIONS=-Dserver.mode=DEVELOPMENT

**Linux/Unix:**
kStart.sh is used start PPM, run the script: 

kStart.sh -development -<server_name> in the <PPM_Home>/bin directory. 

3. **_Picking the right Portlet Categories_** - Besides organizing portlets and making them easier to find, Portlet Categories serve an important function:
    - If you want your portlet to be available on the Project Overview, you must include the "**Project Overview**" category.
    - If you want your portlet to be available on the Team Dashboard, you must include the "**Team Overview**" category.
    - If you want your portlet to be available on the Portfolio Dashboard, you must include the "**Portfolio Overview**" category.
    - If you want your portlet to be available on the Request Dashboard, you must include the "**Request Overview**" category.

4. **_Don't code directly against the raw `data`_** - Working directly on the `data` variable returned by the datasource in Javascript code is often impractical. It is much more convenient to always turn the data from this raw format into a property:value format using this built-in utility method: `let propertyIndexedData = DF.HtmlPlusUtils.utils.indexDataByColumnKey(data, metadata.columnsInfo);`

5. **_Keep in mind that a portlet definition can be included more that once in a Dashboard page_** - Be very careful about using element IDs in your HTML section and retrieving them from your javascript with `document.getElementById('...')`. If the portlet is added multiple times, the IDs won't be unique, and your code may not return the right element. You should instead use: `container.querySelector('#...')`, as `container` specifically refers to the root div of the instance of the portlet where this code runs.  