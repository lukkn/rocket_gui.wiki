All logs are stored in the _logs_ folder with file name _{type}\_log\_{num}\_{configfilename}_, e.g. _sensor\_log\_01\_gse_config_. Logging begins when the 'connect' button is pressed on the home page. Log number {num} increases in ascending order based on files already in the _log_ folder, and {configfilename} corresponds to the name of the config file that was uploaded at the time of connection. 

## Sensor logs
Sensor logs record whenever a packet is received, regardless of whether it contains relevant sensor data. Below is an example of a sensor log:
![Screenshot 2024-04-29 051826](https://github.com/lukkn/rocket_gui/assets/70594133/2ddddf3f-41d9-44df-bd52-90c3905517dd)
For each sensor, {PID}_raw records the unprocessed value received from the telemetry packet, {PID}_value records the value post-unit-conversion and taring (the value displayed on the sensor table and graphs), and {PID}_offset records the amount of offset caused by taring. 

## Actuator logs
Actuator logs only records when there is a change in actuator state. Below is an example of an actuator log:

![Screenshot 2024-04-29 052332](https://github.com/lukkn/rocket_gui/assets/70594133/2650d8f1-81c5-4347-acf9-c7a9b68ffe6d)

Timestamp(ms) indicates the time (beginning at GUI start) when the button is pressed. Both button press and acknowledgement are recorded, any record that includes the suffix "_ack" in its P and ID is an acknowledgement. 
