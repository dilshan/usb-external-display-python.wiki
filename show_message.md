Display specified string in the display panel.

```python
show_message(msg)
```

### Parameters:
* **msg**: Message to display in the panel. The maximum allowed length of this string is 10. 

### Example:

```python
import external_counter.external_counter as counter_api

device_handle = counter_api.ExternalCounter("/dev/ttyACM1")
device_handle.show_message("3.1415")
device_handle.close_device()
```

### See also

* [Constructor](https://github.com/dilshan/usb-external-display-python/wiki/Constructor)
* [show_number](https://github.com/dilshan/usb-external-display-python/wiki/show_number)
* [set_idle_message](https://github.com/dilshan/usb-external-display-python/wiki/set_idle_message)