### pyobiee.executeSQL (in process)

_Sending SQL queries to OBIEE for execution, returns data as a Pandas DataFrame object

**input:**
executeSQLquery(wsdl, username, password, query, executionOptions)
* wsdl: string, url of wsdl; ex. 'http://host:port/analytics-ws/saw.dll/wsdl/v12'
* username: string; ex. 'username'
* password: string; ex. 'password'
* query: string; 'SELECT * FROM dbo.SubjectArea.DataColumn'
* executionOptions: dict object; ex. {"async" : True, "maxRowsPerPage" : 10000, "refresh" : False, "presentationInfo" : True}, where 
"async" - boolean. If True, then asynchronous query execution is enabled. If set to False, then asynchronous query execution is disabled.

[Oracle Docs](https://docs.oracle.com/cd/E28280_01/bi.1111/e16364/structures.htm#BIEIT179)

**output:**
data in Pandas DataFrame format
