## Actuator States
![actuator_states](https://github.com/lukkn/rocket_gui/assets/70594133/788f267b-bb7c-4784-abce-e61aa930cb77)
Control buttons for actuators, not toggle buttons, safe to click multiple times. buttons will be greyed out and cannot be used if the stand is disarmed, or if the MoTE for the specific actuator is disconnected. Automatically updates as autosequence runs. Button states reflect the last SENT command, regardless of whether it is acknowledged.

## Acknowledgements
![actuator_acks](https://github.com/lukkn/rocket_gui/assets/70594133/dba4f040-a2eb-443c-ae61-1cfbad76f3a6)
Indicates whether an acknowledgement packet was received from the MoTEs for the most recent button press. Green checkmark indicates an acknowledgement packet was received and red cross indicates no acknowledgement. You should probably press the button again (Although it is possible that the command was received and executed, but the acknowledgement packet was lost).

## Unpowered States
![actuator_unpowered_state](https://github.com/lukkn/rocket_gui/assets/70594133/f12296ac-e91a-4aa8-aa40-d96ad8be92ba)
Indicates whether an actuator is initially open or closed. If an actuator is inherently open, the button will indicate 'On' on start.  
