Set the system time of the display unit.

```python
set_time(time_info)
```

### Parameters

* **time_info**: Time object to update the system time of the display unit.

### Example

```python
import external_counter.external_counter as counter_api
import datetime

device_handle = counter_api.ExternalCounter("/dev/ttyACM1")
device_handle.set_time(datetime.datetime.now())
device_handle.close_device()
```

### See also

* [Constructor](https://github.com/dilshan/usb-external-display-python/wiki/Constructor)
* [set_date](https://github.com/dilshan/usb-external-display-python/wiki/set_date)
* [set_datetime](https://github.com/dilshan/usb-external-display-python/wiki/set_datetime)