Update system date and time of the display unit.

```python
set_datetime(datetime_info)
```

### Parameters

* **datetime_info**: Date/Time object to update the system date and time.

Due to some limitation of STM32F103C's RTC this function does not update system date. For more information check [low-level API documentation](https://github.com/dilshan/usb-external-display/wiki/API-mode#set-system-date).

### Example

```python
import external_counter.external_counter as counter_api
import datetime

device_handle = counter_api.ExternalCounter("/dev/ttyACM1")
device_handle.set_datetime(datetime.datetime.now())
device_handle.close_device()
```

### See also

* [Constructor](https://github.com/dilshan/usb-external-display-python/wiki/Constructor)
* [set_date](https://github.com/dilshan/usb-external-display-python/wiki/set_date)
* [set_time](https://github.com/dilshan/usb-external-display-python/wiki/set_time)