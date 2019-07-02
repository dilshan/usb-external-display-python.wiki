Forcefully switch display panel to idle mode.

```python
to_idle()
```

### Parameters

```python
import external_counter.external_counter as counter_api

device_handle = counter_api.ExternalCounter("/dev/ttyACM1")
device_handle.to_idle()
device_handle.close_device()
```