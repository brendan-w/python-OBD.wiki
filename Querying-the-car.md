Commands are sent to the car by calling the connection's `query()` function. Simply supply your command as a parameter. This function will block until a response is recieved from the car. The data will then be decoded and returned.

```python
import obd
connection = obd.OBD()

r = connection.query(obd.commands.RPM)
```

The `query()` function will also check whether the command is supported or not. If a command is not marked as supported, it will not be sent to the car, and an empty response will be returned. To force an unsupported command to be sent, there is an optional `force` parameter for your convenience.

```python
import obd
connection = obd.OBD()

# forces the command to be sent
r = connection.query(obd.commands.RPM, force=True)
```