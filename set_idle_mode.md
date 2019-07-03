Set default idle mode the display panel.

```python
set_idle_mode(mode)
```

### Parameters

* **mode**: Idle mode to set as a default. The valid idle modes for firmware version 1.0 are listed in below table:

| mode      | Description                                |
|-----------|--------------------------------------------|
| 0         | Clear display. (Maximum power-saving mode) |
| 1         | Display system time                        |
| 2         | Display system date                        |
| 3         | Display custom message                     |

### Example

```python3
import external_counter.external_counter as counter_api

device_handle = counter_api.ExternalCounter("/dev/ttyACM1")
device_handle.set_idle_mode(1)
device_handle.close_device()
```

### See also

* [Constructor](https://github.com/dilshan/usb-external-display-python/wiki/Constructor)
* [set_time](https://github.com/dilshan/usb-external-display-python/wiki/set_time)
* [set_date](https://github.com/dilshan/usb-external-display-python/wiki/set_date)
* [set_idle_message](https://github.com/dilshan/usb-external-display-python/wiki/set_idle_message)
* [to_idle](https://github.com/dilshan/usb-external-display-python/wiki/to_idle)