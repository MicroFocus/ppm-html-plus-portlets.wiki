- **PPM 9.62+**.  HTML+ portlets were introduced in PPM 9.55, but this tutorial leverages some improvements that were introduced in later versions (_multi-datasources, code formatting in editors_). 
- **PPM running in Development Mode**. All code in HTML+ portlets definition will be read-only if you're running PPM in Production mode, which is the default setting. To start your server in Development Mode, check the [PPM Online Help](https://admhelp.microfocus.com/ppm/en/latest/Help/Content/SA/InstallAdmin/enable-development-mode.htm).
- **Some basic skills in SQL/HTML/Javascript**. CSS might also be needed if you want your portlet to look great.
- **A PPM Admin account** with the "_PPM Configuration_" license and the "_System: Edit Portlet Definitions_" access grant.
- **HTML+ Feature Toggle turned ON**. Check in the admin console "Feature Toggle" menu, and make sure that the "HTML+ Builder Portlet" feature is enabled.

![Make sure the feature circled in red is turned on](images/feature_toggle_html_plus.png)
 

Once you made sure that all the prerequisites are met, we can move on and create our [Dashboard Datasource](Create-the-Dashboard-Datasource).



> Keep in mind that these are the prerequisites for **_creating_** new HTML+ portlets and _**editing**_ existing portlet definitions - you will still be able to import existing HTML+ portlet definitions and use HTML+ portlets on the dashboard if the PPM server runs in Production mode and the HTML+ Portlet feature Toggle is disabled.