Sending a command
-----------------

Commands are sent to the car by calling the `query()` function. Simply supply your command as a parameter. This function will block until a response is recieved from the car. The data will then be decoded and returned.

	import obd
	connection = obd.OBD()

	r = connection.query(obd.commands.RPM)

The `query()` function will also check whether the command is supported or not. If a command is not marked as supported, it will not be sent to the car, and an empty response will be returned (see below). To force an unsupported command to be sent, there is an optional `force` parameter for your convenience.

	import obd
	connection = obd.OBD()

	r = connection.query(obd.commands.RPM, True) # forces the command to be sent

Query responses
---------------

The `query()` function returns `Response` objects. These objects have the following properties:

+ value
+ unit
+ raw_data