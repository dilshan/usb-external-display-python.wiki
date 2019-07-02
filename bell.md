Activate audio buzzer in the display panel.

```python
bell()
```

### Example

```python
import external_counter.external_counter as counter_api

device_handle = counter_api.ExternalCounter("/dev/ttyACM1")
device_handle.bell()
device_handle.close_device()
```