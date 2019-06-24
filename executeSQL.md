### pyobiee.executeSQLquery (in process)

_Sending SQL queries to OBIEE for execution, returns data as a Pandas DataFrame object

**input:**
executeSQLquery(wsdl, username, password, query, executionoptions)
* wsdl: string, url of wsdl; ex. 'http://host:port/analytics-ws/saw.dll/wsdl/v12'
* username: string; ex. 'username'
* password: string; ex. 'password'
* query: string; 'SELECT * FROM dbo.SubjectArea.DataColumn'
* executionoptions: dict object;

**output:**
data in Pandas DataFrame format
