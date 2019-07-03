Set the system date of the display unit.

```python
set_date(date_info)
```

### Parameters

* **date_info**: Date object to update the system date of the display unit.

Due to some limitation of STM32F103C's RTC this function is not supported in firmware version 1.0. For more information check [low-level API documentation](https://github.com/dilshan/usb-external-display/wiki/API-mode#set-system-date).

### Example

```python
import external_counter.external_counter as counter_api
import datetime

device_handle = counter_api.ExternalCounter("/dev/ttyACM1")
device_handle.set_date(datetime.datetime.now())
device_handle.close_device()
```

### See also

* [Constructor](https://github.com/dilshan/usb-external-display-python/wiki/Constructor)
* [set_time](https://github.com/dilshan/usb-external-display-python/wiki/set_time)
* [set_datetime](https://github.com/dilshan/usb-external-display-python/wiki/set_datetime)