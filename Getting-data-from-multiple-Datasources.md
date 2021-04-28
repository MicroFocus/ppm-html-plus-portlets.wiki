You can query other datasources than the one declared upon Portlet definition creation. However, for security reasons, you must declare every datasource that you want to access from an HTML+ portlet before being able to leverage them in your Javascript code.

First of all, you must ensure that the feature Toggle to access additional datasources it turned on:

![Extra datasource Feature Toggle](images/extra_datasource_feature_toggle.png)

To declare extra datasources in your HTML+ portlet, scroll to the bottom of the portlet definition (_below the Javascript code section_), and pick any extra datasource you want to access in the auto-complete field. Then save the portlet definition, and a list of the authorized extra datasource will be listed at the bottom of the portlet definition page, along with their Reference Code. This information is very important, as extra datasources are retrieved with their reference code in your Javascript code.

Let's pick the built-in "Staffing Profiles List" datasource, and save. This extra datasource is then listed at the bottom of the portlet definition, along with its reference code (_STAFFING_PROFILE_LIST_1).

![Extra datasource: Staffing Profiles List](images/extra_datasource_list.png)

Since this extra datasource has a filter that lets you return all staffing profiles that have a specific manager, let's change our code so that whenever a line is clicked in the User List, we'll show a message listing all the Staffing profiles that this User is a manager of. Here's the Javascript code:

```javascript
// Replacing raw data by property-indexed data
data = DF.HtmlPlusUtils.utils.indexDataByColumnKey(data, metadata.columnsInfo);

// Inserting filter value in input field
if (filters['FULL_NAME_CONTAINS'] && filters['FULL_NAME_CONTAINS'].length > 0) {
  container.querySelector('#fullname-filter-input').value = filters['FULL_NAME_CONTAINS'][0].id;
}

let getStaffingProfilesInfo = function(userId) {
  
  // Defining the filter with User ID for Staffing profile manager
  let spFilter = {'MANAGER': [{'id':userId}]};
  
  dataProvider.getDatasourceData('_STAFFING_PROFILE_LIST_1', spFilter, function(spData) {
    if (!spData.data || spData.data.length == 0) {
      alert('This user does not manage any Staffing Profile');
    } else if (spData.data.length == 1) {
      let staffingProfiles = DF.HtmlPlusUtils.utils.indexDataByColumnKey(spData.data, spData.columnsInfo);
      alert('This user manages one Staffing Profile: '+ staffingProfiles[0].STAFF_PROF_NAME);
    } else {
      let staffingProfiles = DF.HtmlPlusUtils.utils.indexDataByColumnKey(spData.data, spData.columnsInfo);
      alert('This user manages the following staffing Profiles:\n' +
            staffingProfiles.map((sp) => sp.STAFF_PROF_NAME).join('\n') );
    }
  });
}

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

    // Modifying row to get staffing profile info for the user when clicked.
    rowTr.onclick = function() {
      getStaffingProfilesInfo(row.USER_ID);
    }
    
    container.querySelector('#ppm-users-table').appendChild(rowTr);
  });
  
  // Change color of table header
  if (filters['HEADER_COLOR'] && filters['HEADER_COLOR'].length > 0) {
    container.querySelector('#ppm-users-table').rows[0].style = 'color:' + filters['HEADER_COLOR'][0].id;
  }
}

// Define the logic that will be called when pressing the button.
container.querySelector('#fullname-filter-button').onclick = function() {
  
  // First we update the filters object with the value from the input box.
  if (container.querySelector('#fullname-filter-input').value) {
    filters['FULL_NAME_CONTAINS'] = [{'id': container.querySelector('#fullname-filter-input').value}];
  } else {
    filters['FULL_NAME_CONTAINS'] = [];
  }
  
  // Then we retrieve data from datasource again with updated filter.
  dataProvider.getData(filters, function(newData) {
    console.log(newData);
    let indexedNewData = DF.HtmlPlusUtils.utils.indexDataByColumnKey(newData.data, newData.columnsInfo);
    refreshTableContent(indexedNewData);
  });
}

// Fill table with user info.
refreshTableContent(data);
```

Now, you'll get a message when clicking one user in the list:

![Click user, get message](images/clicked_user_sp_popup.png)

Pfew, that's quite a large piece of Javascript we're having here! We might want to better organize our code and move some of that logic to some distinct javascript library file. Let's look how to do it in [our next step](Working-with-third-party-Javascript-libraries).
