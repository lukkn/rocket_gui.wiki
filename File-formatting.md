All file uploaded to the GUI must be .csv files.

## Config
Config files must have the header: **[Mote id, Sensor or Actuator, Interface Type, Human Name, Pin, P and ID, Unit, Unpowered State]** and PIDs cannot overlap. 

The following are a list of permitted inputs for each column:

* Mote id: 1, 2, 3, 4

* Sensor or Actuator: sensor, actuator

* Interface Type: servoPWM_12V, Bang-Bang, FireX, Watchdog, Teensy ADC, i2c ADC 1ch, i2c ADC 2ch, FlowMeterCounter, servoPWM, Binary GPIO, i2c ADC 2ch PGA2, i2c ADC 2ch PGA4, i2c ADC 2ch PGA8, i2c ADC 2ch PGA16, i2c ADC 2ch PGA32, i2c ADC 2ch PGA64, i2c ADC 2ch PGA128, ADC Internal Temp, SPI_ADC 1ch, SPI_ADC 2ch, SPI_ADC_2ch PGA2, SPI_ADC_2ch PGA4, SPI_ADC_2ch PGA8, SPI_ADC_2ch PGA16, SPI_ADC_2ch PGA32, SPI_ADC_2ch PGA64, SPI_ADC_2ch PGA128, BMP_ALT, Icarus_IMU, Volt_Monitor, Loop_timer, BMP_TEMP, BMP_Pressure

* Human Name: _Any string_

* Pin: _Any integer_

* P and ID: _Any string_

* Unit: Volts, PSI_S1k, PSI_H5k, PSI_M1k, PSI_M5k, Degrees C, C Internal, lbs_tank, lbs_engine, alt_ft, alt_hpa, alt_C, g_force, loop_ms, Rail_Voltage, 

* Lora_Data, lbm_10k

* Unpowered State: Open, Closed

All inputs are whitespace and case sensitive.

Example:
![Screenshot 2024-04-29 045209](https://github.com/lukkn/rocket_gui/assets/70594133/f7c7f2e7-8b62-41a8-aaca-df12deb0d7bb)

## Autosequence
Autosequence files must have the header **[P and ID, State, Time(ms), Comments]**, and cannot include any PIDs that are not defined in the config file as an actuator. 'State' for each command must be either 'True' or 'False'

Example:

![Screenshot 2024-04-29 045301](https://github.com/lukkn/rocket_gui/assets/70594133/ca32f7e7-b643-47e4-9b8a-587ba287ec6f)


## Abort sequence
Like Autosequence files, abort sequence files must have the header **[P and ID, State, Time(ms), Comments]**, and cannot include any PIDs that are not defined in the config file as an actuator. 'State' for each command must be either 'True' or 'False'

Example:

![Screenshot 2024-04-29 045237](https://github.com/lukkn/rocket_gui/assets/70594133/791fafaa-71ed-45cb-a13b-da4c95fa3950)
