Check device communication channel is opened or initialized.

```python
is_open()
```

This function returns `True` if the device communication channel is available. `False` if the device communication channel is closed, not initialized or not available.

### Example

```python
import external_counter.external_counter as counter_api

device_handle = counter_api.ExternalCounter("/dev/ttyACM1")
if device_handle.is_open():
   print("Display module is available and ready.")
else:
   print("Display module is not available")
device_handle.close_device()
```

### See also

* [Constructor](https://github.com/dilshan/usb-external-display-python/wiki/Constructor)
* [close_device](https://github.com/dilshan/usb-external-display-python/wiki/close_device)