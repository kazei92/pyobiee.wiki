### pyobiee.executeSQL (in process)

Sends SQL queries to OBIEE for execution, returns data as a Pandas DataFrame object
***

**input:**
executeSQLquery(wsdl, username, password, query, executionOptions)
* wsdl: string, url of wsdl; ex. 'http://host:port/analytics-ws/saw.dll/wsdl/v12'
* username: string; ex. 'username'
* password: string; ex. 'password'
* query: string; 'SELECT * FROM dbo.SubjectArea.DataColumn'
* executionOptions: dict object; ex. {"async" : True, "maxRowsPerPage" : 10000, "refresh" : False, "presentationInfo" : True}, where\
"async" : boolean, (If True, then asynchronous query execution is enabled, if False, then asynchronous query execution is disabled)\
"maxRowsPerPage" : int, (the maximum number of rows to be returned)\
"refresh" : boolean, (If True, then the server re-submits the query to refresh the data. IF False, then the OBIEE uses data in the cache)\

[Oracle Docs](https://docs.oracle.com/cd/E28280_01/bi.1111/e16364/structures.htm#BIEIT179)

**output:**
data in Pandas DataFrame format