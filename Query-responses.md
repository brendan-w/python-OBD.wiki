The `query()` function returns `Response` objects. These objects have the following properties:

| Property | Description                               |
|----------|-------------------------------------------|
| value    | The decoded value from the car            |
| unit     | The units of the decoded value (see [utils.py](https://github.com/brendanwhitfield/python-OBD/blob/master/obd/utils.py#L37-L57)) |
| raw_data | The raw serial data recieved from the car |
| time     | Timestamp of response (as given by [`time.time()`](https://docs.python.org/2/library/time.html#time.time)) |

The `value` property typically contains numeric values, but can also hold complex structures (depending upon the command being decoded).

If python-OBD is unable to retrieve a response from the car, an empty `Response` object will be returned. Use `is_null()` to check for empty responses.