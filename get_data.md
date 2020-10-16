### pyobiee.get_data

Downloads report's data from OBIEE
***

**input:**
get_data(query_type, path_or_sql, wsdl, username, password, reportpath)
* query_type: _string_; possible values are 'report' or 'sql'
* path_or_sql: _string_; 
either a report path, example: '\somefolder\somesubfolder\ReportName'
or a sql query, example 'SELECT * FROM dbo.SubjectArea.DataColumn''
* wsdl: _string_, url of the service, example: 'http://host:port/analytics-ws/saw.dll/wsdl/v12'
* username: _string_; example: 'IvanIvanovich'
* password: _string_; example: '28QSAfsqs'

**output:**
Pandas DataFrame