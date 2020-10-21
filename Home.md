# Getting started:
There are two services :<br>
* [SAWSessionService](https://docs.oracle.com/cd/E21764_01/bi.1111/e16364/methods.htm#BIEIT240) - authentication service
* [XMLViewService ](https://docs.oracle.com/cd/E21764_01/bi.1111/e16364/methods.htm#BIEIT335) - service for retrieving results from OBIEE Presentation 
Services in XML format.

One can use them in order to develop own functions.

I have [wrapped](https://github.com/kazei92/pyobiee/blob/master/pyobiee/classes.py) the 2 services to use them in more "pythonic" way.

# API
## Classes:
1. [pyobiee.SAWSessionService](https://github.com/kazei92/pyobiee/wiki/SAWSessionService), <br> 
methods: logon, logoff, get_current_user, get_session_environment, get_session_variable, impersonate, keep_alive, bind
2. [pyobiee.XMLViewService](), <br> 

## Functions:
* [pyobiee.get_data()](https://github.com/kazei92/pyobiee/wiki/get_data)