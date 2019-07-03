Display the specified number in the display panel.

```python
show_number(number)
```

### Parameters

* **number**: Number to display in the panel.

### Example

```python
import external_counter.external_counter as counter_api

device_handle = counter_api.ExternalCounter("/dev/ttyACM1")
device_handle.show_number(747)
device_handle.close_device()
```

### See also

* [Constructor](https://github.com/dilshan/usb-external-display-python/wiki/Constructor)
* [show_message](https://github.com/dilshan/usb-external-display-python/wiki/show_message)
* [set_idle_number](https://github.com/dilshan/usb-external-display-python/wiki/set_idle_number)