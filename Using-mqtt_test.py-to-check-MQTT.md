# The mqtt_test.py utility

This is a small utility that can help debug problems when running MQTTSubscribe. It reads the WeeWX configuration file (typically weewx.conf) for the necessary MQTT options to connect and subscribe to the topics.  As the topic data is received it is written to the console.

The configuration file can actually be stripped down to just the MQTTSubscribeDriver or MQTTSubscribeService stanzas. This allows one to get the MQTT configuration correct prior to configuring WeeWX.

Optionally, the MQTT options can be passed in as parameters. These will override the options in the configuration file. This enables one to quickly and easily determine the correct MQTT options needed.

A couple of key parameters are --type and --records. The --type contols which stanza, MQTTSubscribeDriver or MQTTSubscribeService is read. The --records controls how many MQTT 'records' are processed. The default is to loop forever.

Invoke the utility with --help to see all the parameters.
