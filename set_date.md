Set the system date of the display unit.

```python
set_date(date_info)
```

### Parameters

* **date_info**: Date object to update the system date of the display unit.

### Example

```python
import external_counter.external_counter as counter_api

device_handle = counter_api.ExternalCounter("/dev/ttyACM1")
device_handle.set_date(datetime.datetime.now())
device_handle.close_device()
```