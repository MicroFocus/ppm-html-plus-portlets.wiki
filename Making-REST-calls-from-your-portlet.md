Making REST calls from your HTML+ portlet lets you easily modify PPM data.

For the sake of the example, let's create a simple HTML+ portlet that updates the status of a Task to "Cancelled" when a task ID is entered.

This portlet won't need any datasource, so feel free to create a dummy datasource always returning a single row with one column and use it for the portlet definition.

HTML code:
```html
Enter a valid Task ID: <input id="cancel-task-id" type="text"/>
<button type="button" id="cancel-task-button">Click to cancel the task</button>
```

For the sake of code clarity, in our example code below we will use the `fetch()` method that doesn't work in IE11. Feel free to use different ways of making your REST calls if you want to support old browsers.
Also, we will not include any error checking code (_task ID is invalid, task doesn't exist, current user doesn't have access to the task, etc._). 

Javascript Code:
```javascript
container.querySelector('#cancel-task-button').onclick = function() {
  let taskId = container.querySelector('#cancel-task-id').value;
  
  // GET call to get task name
  fetch('/itg/rest2/pm/tasks/'+taskId+'?alt=application/json')
  .then(function(response) {
    let taskName = response.json().name;
    
    // POST call to set status to Cancelled
    fetch('/itg/rest2/pm/tasks/'+taskId+'/changeStatus',
      {
        headers: {
          'Accept': 'application/json',
          'Content-Type': 'application/json'
        },
        method: "POST",
        body: '{ "statusCode": 7 }' // 7 is the status code for cancelled.
      }).then(function() {
        alert('Task "'+taskName+'" cancelled.');
      });
    });
}
```

There's a few things to note when making REST calls to PPM in your HTML+ portlet:
- Javascript loves JSon, but PPM REST APIs will return XML by default whenever they support XML. You'll need to explicitely set the response content type to JSon, either by setting the header `'Accept': 'application/json'` or by adding the URL parameter `alt=application/json`.
-  All REST calls to PPM from the HTML+ portlet code will be done with the session of the browser, so while authenticated as the user currently logged into PPM. You don't need to pass any authentication credential, and you should NOT try to make REST calls while authenticated as a different PPM user. This may change the whole browser session to that of the new user, and moreover it will not be secure since the other credentials will be available in clear in your code.
- Unlike when calling PPM REST APIs from a REST Client, **never** call `GET /rest2/logout` when you have finished your REST calls, as this will end the current session and log the user out of PPM!

That concludes our tutorial on PPM HTML+ portlets. Any [questions?](Questions)