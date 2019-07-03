Configure the idle message of the display unit.

```python
set_idle_message(msg)
```

### Parameters

* **msg**: Idle message to display in the panel. The maximum allowed length of this string is 10.

### Example

```python
import external_counter.external_counter as counter_api

device_handle = counter_api.ExternalCounter("/dev/ttyACM1")
device_handle.set_idle_message("1969 07 20")
device_handle.close_device()
```

### See also

* [Constructor](https://github.com/dilshan/usb-external-display-python/wiki/Constructor)
* [set_idle_number](https://github.com/dilshan/usb-external-display-python/wiki/set_idle_number)
* [set_idle_mode](https://github.com/dilshan/usb-external-display-python/wiki/set_idle_mode)