Set idle message of the display unit as a number.

```python
set_idle_number(number)
```

### Parameters

* **number**: Idle message to display in the panel as a number.

### Example

```python
import external_counter.external_counter as counter_api

device_handle = counter_api.ExternalCounter("/dev/ttyACM1")
device_handle.set_idle_number(2.718281)
device_handle.close_device()
```

### See also

* [Constructor](https://github.com/dilshan/usb-external-display-python/wiki/Constructor)
* [set_idle_message](https://github.com/dilshan/usb-external-display-python/wiki/set_idle_message)
* [set_idle_mode](https://github.com/dilshan/usb-external-display-python/wiki/set_idle_mode)