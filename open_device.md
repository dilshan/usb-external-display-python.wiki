Reopen communication channel with the display panel.

```python
open_device(port='')
```

### Parameters

* **port**: (_optional_) Serial communication port to link with the display panel. If this parameter is not specified library reopen last port name/path.

### Example

```python
import external_counter.external_counter as counter_api

device_handle = counter_api.ExternalCounter("/dev/ttyACM1")
device_handle.close_device()

device_handle.open_device()
device_handle.show_message("1.50659")
device_handle.close_device()
```

### See also

* [Constructor](https://github.com/dilshan/usb-external-display-python/wiki/Constructor)
* [close_device](https://github.com/dilshan/usb-external-display-python/wiki/close_device)
* [is_open](https://github.com/dilshan/usb-external-display-python/wiki/is_open)