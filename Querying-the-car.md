Commands are sent to the car by calling the connection's `query()` function. Simply supply your command as a parameter. This function will block until a response is recieved from the car. The data will then be decoded and returned.

```python
import obd
connection = obd.OBD()

r = connection.query(obd.commands.RPM)
```

The `query()` function will also check whether the command is supported or not. If a command is not marked as supported, it will not be sent to the car, and an empty response will be returned (see below). To force an unsupported command to be sent, there is an optional `force` parameter for your convenience.

```python
import obd
connection = obd.OBD()

r = connection.query(obd.commands.RPM, True) # forces the command to be sent
```

Query responses
---------------

The `query()` function returns `Response` objects. These objects have the following properties:

| Property | Description                               |
|----------|-------------------------------------------|
| value    | The decoded value from the car            |
| unit     | The units of the decoded value (see [utils.py](https://github.com/brendanwhitfield/python-OBD/blob/master/obd/utils.py#L37-L57)) |
| raw_data | The raw serial data recieved from the car |

The `value` property typically contains numeric values, but can also hold complex structures (depending upon the command being decoded).

If python-OBD is unable to retrieve a response from the car, an empty `Response` object will be returned. Use `is_null()` to check for empty responses.