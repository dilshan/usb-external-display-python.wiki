Clear all 10 digits of the display panel.

```python
clear_display()
```

### Example

```python
import external_counter.external_counter as counter_api

device_handle = counter_api.ExternalCounter("/dev/ttyACM1")
device_handle.clear_display()
device_handle.close_device()
```