### Introduction

When creating a [Simple Data Pipe](https://developer.ibm.com/clouddataservices/simple-data-pipe/) Connector, it is possible to replace the default connector pages (i.e., Connect, Pick Tables, etc.) with customized versions.

This tutorial will guide you through making and using a custom Connect page. The same steps can apply for creating custom versions of other pages. It will use the SugarCRM connector created in an earlier [tutorial](https://github.com/ibm-cds-labs/pipes-sdk/wiki/Creating-Your-Own-Simple-Data-Pipe-Connector-%28using-the-high-level-API%29).

The SugarCRM connector originally created had the SugarCRM site URL hard coded in the `connectorUtil.js`. For this tutorial, a custom Connect page will be created which allows for the SugarCRM site url to be entered in the Connect page.

### Pre-requisites

Please follow [Creating Your Own Simple Data Pipe Connector (using the high level API)](https://github.com/ibm-cds-labs/pipes-sdk/wiki/Creating-Your-Own-Simple-Data-Pipe-Connector-%28using-the-high-level-API%29) for instructions on creating your own connector.

### Creating the Connect page template

##### Add a Connect page template to the connector

1. Create a __templates__ folder in the connector's __lib__ directory (e.g., _/pipes.connector.sugarcrm65x/lib/templates_)
2. Copy the `pipeDetails.connection.html` file in _/pipes/apps/templates_ into your connector's `templates` directory
3. From a command prompt run `npm install` if the connector was added to Simple Data Pipe using `npm install`
4. Restart Simple Data Pipe

Simple Data Pipe is now able to find and use the connector's version of the Connect template!

##### Add the site url field to the page template

The connector's `pipeDetails.connection.html` can be editted to include desired information and input fields:

1. Edit the connector's `pipeDetails.connection.html`  

	1. Remove the `useSandbox` checkbox. The following section should be removed:

		```
	<div class="form-group" ng-show="selectedConnector.id == 'SalesForce'">
        <div class="col-sm-offset-3 col-sm-9">
          <div class="checkbox">
            <label>
              <input type="checkbox" value="" ng-model="selectedPipe.useSandbox">
                Use the {{selectedConnector.label}} sandbox<br />
                <strong>Only use this option if your {{selectedConnector.label}} administrator set up a sandbox for you or your organization.</strong>
            </label>
          </div>
        </div>
      </div>
		``` 
	
	2. Add the url form fields (where the above section was removed):

		```
		<div class="form-group" ng-class="{'has-error':!pipeConnectionForm.siteUrl.$pristine && pipeConnectionForm.siteUrl.$invalid}">
          <label for="siteUrl" class="control-label col-sm-3">Site url</label>
          <div class="col-sm-9">
              <input type="url" class="form-control" name="siteUrl" id="siteUrl" required ng-model="selectedPipe.siteUrl" placeholder="{{!pipeConnectionForm.clientSecret.$pristine && pipeConnectionForm.clientSecret.$invalid ? 'SugarCRM site url is required' : 'http://127.0.0.1:80/sugarcrm'}}">
          </div>
      </div>
		```
		
	3. Remove the `alert-warning` div:
	
		```
		<div class="alert alert-warning" ng-show="selectedConnector.id == 'SalesForce'">
			<p>
				<span class="glyphicon glyphicon-warning-sign"></span> If you've just added Simple Data Pipe to {{selectedConnector.label}}, you need to wait ~10 minutes before you can connect.
			</p>
		</div>
		```
		
	4. Remove the `OAuth callback` section:
	
		```
		<section>
			<h2>
				Add your OAuth callback to {{selectedConnector.label}}
			</h2>
			<p>
				Copy and paste this callback URL into your {{selectedConnector.label}} app.
			</p>
			<form class="form-horizontal">
				<div class="form-group">
					<label class="control-label col-sm-3">Callback URL</label>
					<div class="col-sm-9">
						<p class="form-control-static">{{oauthCallback}}</p>
					</div>
				</div>
			</form>
		</section>
		```
		
	5. Update the consumer key and consumer secret instructions:
	
		```
		<h2>
			Add your consumer key, consumer secret, and site url
		</h2>
		<p>
			In the {{selectedConnector.label}} OAuth page, copy your consumer key and secret and paste them here.
			From the {{selectedConnector.label}} config.php, copy the site_url and paste it here.
			Then click the connect button.
		</p>
		```
		
##### Update the connector's JavaScript

The connector's JavaScript files should be updated accordingly:

1. Edit the connector's `connectorUtil.js`:

	* Remove the `var siteUrl = ` line
	* Change the `oauthEndPoint` object to a function:

		###### connectorUtil.js#oauthEndPoint  
		
		```	
		oauthEndPoint: function(pipe) {
		   return {
			   redirect: global.getHostUrl() + "/authCallback",
			   rest: pipe.siteUrl + "/service/v4/rest.php",
			   approveRequestToken: pipe.siteUrl + "/index.php?module=OAuthTokens&action=authorize&token=",
			   requestAccessToken: pipe.siteUrl  + "/service/v4/rest.php?method=oauth_access_token&oauth_verifier="
		   }
		}
		```
		
	* Find and replace all instances of `.oauthEndPoint.` to `.oauthEndPoint(pipe).` There should be three instances in __connectorUtil.js#oauthClient__ and one instance in __connectorUtil.js#\_getMethod__

2. Edit the connector's `index.js`:

	* Find and replace all instances of `oauthEndPoint` to `oauthEndPoint(pipe)` There should be one instances in __index.js#connectDataSource__  

3. From a command prompt run `npm install` if the connector was added to Simple Data Pipe using `npm install`

4. Restart Simple Data Pipe

The Connect page will now show the updated template and the connector will make use of new site url field!

###### Simple Data Pipe's Connect page:
![Connect page] (https://github.com/ibm-cds-labs/pipes.connector.sugarcrm/blob/master/resources/pipesconnectpage.png)

### Guidelines

The guidelines should be reviewed when trying to customize a Simple Data Pipe page template.

##### Page templates 

When creating page templates:

* The file name must be of the format: `pipeDetails.[tabName].html`  

	where __[tabName]__ corresponds to the tab/page (i.e., _connection_, _tables_, etc) being replaced
	
* The file must be located in a `templates` directory within the connector directory (at the same level as the connector's `index.js`).

* Some available JavaScript objects and functions include:

	* `selectedPipe` - the current pipe object
	* `selectedConnector` - the current connecter object
	* `savePipe(options)` - function to save the current pipe object

		where __options__ is a JavaScript object containing:
		* __connect__: (optional) true, if connection to data source should be made after pipe object is saved
		* __nextTab__: (optional) name of next tab to switch to after pipe object is saved
	
* Data added to the `selectedPipe` will be persisted and available in the connector's JavaScript `pipe` object.

##### Custom JavaScript

If necessary custom JavaScript controllers (which can be referenced in the custom template) can also be added. When creating custom controllers:

* The controller file name must be of the format: `[tabName].js`  

	where __[tabName]__ corresponds to the tab/page (i.e., _connection_, _tables_, etc) being replaced
	
* The file must be located in a `controllers` directory within the connector directory (at the same level as the connector's `index.js`).

* AngularJS services can be used within the controller
	
To add custom JavaScript:

1. Create a __controllers__ folder in the connector's __lib__ directory (e.g., _/pipes.connector.sugarcrm65x/lib/controllers_)

2. Create a JavaScript file in the __controllers__ directory. The name of the  file should reflect the page/tab the controller applies to (i.e., _connection.js_, _tables.js_, etc)

3. Edit the JavaScript file and add custom controller code:

	```
	function($scope, $http, $location, $stateParams, pipesService) {
	   $scope.tabName = $stateParams.tab;
    
	   //insert code here

	}
	``` 

### Troubleshooting

##### Logging 
 
Console logging messages that appear in the development environment can be added using `console.log()`

##### Custom template not being displayed

* Check browser for JavaScript errors
* Check development environment console for errors when starting Simple Data Pipe
* Confirm connector page template name matches expected page/tab html names (i.e.,  `pipeDetails.connection.html`, etc)
* Confirm connector page template is present under _/[connectorDirectory]/lib/templates_

##### Custom controller not being called

* Check browser for JavaScript errors
* Check development environment console for errors when starting Simple Data Pipe
* Confirm connector controller JavaScript file name matches expected page/tab names (i.e.,  `connection.js`, etc)
* Confirm connector controller JavaScript file is present under _/[connectorDirectory]/lib/controllers_

### Resources

The resulting connector and complete files from this tutorial can be found in the [connector-pipes-sdk-custom-page branch](https://github.com/ibm-cds-labs/pipes.connector.sugarcrm/tree/connector-pipes-sdk-custom-page) of the SugarCRM connector GitHub repo.  

See the [Simple Data Pipe GitHub repo](https://github.com/ibm-cds-labs/pipes), the [pipes-sdk GitHub repo](https://github.com/ibm-cds-labs/pipes-sdk), and the [Simple Data Pipe landing page](https://developer.ibm.com/clouddataservices/simple-data-pipe) for additional information and resources.  
