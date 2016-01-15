### pipes-sdk

The [Simple Data Pipe](https://developer.ibm.com/clouddataservices/simple-data-pipe/) application includes connectors for multiple data sources as well as the ability to implement your own connector. For creating your own connector, the data pipe provides two approaches (using the [pipes-sdk](https://github.com/ibm-cds-labs/pipes-sdk)):

*  The **advanced approach** (extending [connector.js](https://github.com/ibm-cds-labs/pipes-sdk/blob/master/lib/connectors/connector.js)) requires you to handle the authentication and to configure all the steps of the pipe run (i.e., fetch data from source, copy data into Cloudant, etc).
* The **simplified approach** (extending [connectorExt.js](https://github.com/ibm-cds-labs/pipes-sdk/blob/master/lib/connectors/connectorExt.js)) handles the latter half of the pipe run for you and only requires you to handle the authentication and fetching of records from the data source.

### Resources

* [Simple Data Pipe](https://developer.ibm.com/clouddataservices/simple-data-pipe/)
* [Setting up a development environment for Simple Data Pipe](https://github.com/ibm-cds-labs/pipes/wiki/Instructions-for-setting-up-a-local-dev-environment-for-Simple-Data-Pipe)
* [Implementing a new connector using the high-level API](https://developer.ibm.com/clouddataservices/create-your-own-cloud-etl-connector-easy/)
* [Implementing a new connector using the low-level API](https://developer.ibm.com/clouddataservices/create-your-own-cloud-etl-connector-advanced/)
* [Installing a connector](https://github.com/ibm-cds-labs/pipes/wiki/Installing-a-Simple-Data-Pipe-Connector)