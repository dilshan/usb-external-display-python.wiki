Create a new USB external display object.

```python
__init__(port)
```
### Parameters

* **port**: device name/path and its value depending on the operating system and hardware architecture of the system. For example in Linux based systems port vale may be `/dev/ttyACM0` in Windows, the port value may be `COM4`.  

### Example

```python
import external_counter.external_counter as counter_api

device_handle = counter_api.ExternalCounter("/dev/ttyACM1")
device_handle.close_device()
```

### See also

* [open_device](https://github.com/dilshan/usb-external-display-python/wiki/open_device)
* [close_device](https://github.com/dilshan/usb-external-display-python/wiki/close_device)