# Date/Time processing

## Ignoring date/time in MQTT message

If the date/time in the MQTT payload is unreliable, it can ignored by setting use_server_datetime to true. When set to true, as the MQTT data is added to the queue its dateTime element is set to the current time.

## MQTTSubscribeService processing

The MQTTSubscribeService assumes that the data arrives via in 'close to' chronological order and attempts to ensure that the data belongs to the packet/record that is augmenting. It does this by ignoring queue data that is before a calculated start time and not pulling data from the queue that is after the end time. For loop packet binding, the start time is the time of the previous packet. For archive record binding, the start time is the current record's time minus the current record's interval. For both the packet and record, the end time is the time in the current packet or record respectively.

Due to things such as clock skew, network lag, compute time, etc., this date/time checking is very often too restrictive. Both the start time and end time can be adjusted via adjust_start_time and adjust_end_time respectively. The value of adjust_start_time is used to decrease the start time that many seconds. And the end time is increased by adjust_end_time seconds. This increases the window of time that is considered valid. Effectively allowing MQTT data that has earlier or later time to be added to the packet/record.

If increasing the time window is not enough, the start date/time processing can be ignored by setting ignore_start_time to true and the end date/time processing can be ignored by setting ignore_end_time to true. When ignore_start_time is true, the start time is set to the first queue element's time in the queue. When ignore_end_time is true, the end time is set to the last queue element's time.
