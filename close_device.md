Close communication channel with the display panel.

```python
close_device(self)
```

### Example

```python
import external_counter.external_counter as counter_api

device_handle = counter_api.ExternalCounter("/dev/ttyACM1")
device_handle.close_device()
```python