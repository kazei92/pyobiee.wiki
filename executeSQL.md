### pyobiee.executeSQL (in process)

Sends SQL queries to OBIEE for execution, returns data as a Pandas DataFrame object
***

**input:**
executeSQLquery(wsdl, username, password, query, executionOptions)
* wsdl: _string_, url of wsdl; example: 'http://host:port/analytics-ws/saw.dll/wsdl/v12'
* username: _string_; example: 'IvanIvanovich'
* password: _string_; example: '28QSAfsqs'
* query: _string_; example: 'SELECT * FROM dbo.SubjectArea.DataColumn'
* executionOptions: _dict object_;\
example: _{"async" : True, "maxRowsPerPage" : 10000, "refresh" : False, "presentationInfo" : True}_
\
where:\
"async" : _boolean_, (If True, then asynchronous query execution is enabled, if False, then asynchronous query execution is disabled)\
"maxRowsPerPage" : _int_, (the maximum number of rows to be returned)\
"refresh" : _boolean_, (If True, then the server re-submits the query to refresh the data. IF False, then the OBIEE uses data in the cache) [more info in Oracle Docs](https://docs.oracle.com/cd/E28280_01/bi.1111/e16364/structures.htm#BIEIT179)

**output:**
data in Pandas DataFrame format