## Uploading sequence files
![upload_autosequence](https://github.com/lukkn/rocket_gui/assets/70594133/1d33236d-55c9-4d46-b2d0-c85f96bf683e)
Use the upload icon to upload files. If a sequence is uploaded the file name will be displayed. When no file is uploaded, a message will indicate 'No {sequence_name} file' in red. Files must have the correct header, and must only contain actuators defined in the config file uploaded. Incompatible files will cause an error message. 

## Navigating between pages
![sequence_toggle](https://github.com/lukkn/rocket_gui/assets/70594133/1e3c9f75-182e-4e21-b57a-3983a750b90b)
Use the nav bar to switch between displays of different sequences. 

## Control buttons
![autosequence_buttons](https://github.com/lukkn/rocket_gui/assets/70594133/d85d178f-d670-41f2-91d6-cb13ebce4b69)
Launch button executes the autosequence. Cancel button stops the execution. Abort button stops the autosequence and executes the abort sequence. Autosequence cannot be launched if there is no abort sequence uploaded, or if the stand is disarmed.

## Autosquence display
![autoseq_display](https://github.com/lukkn/rocket_gui/assets/70594133/44dfd376-9b5c-4727-a3eb-c4a3c0557a4e)
The contents of the autosequence file is displayed when uploaded. Executed commands are highlighted green.

## Abort sequence display
![abort_sequence_display](https://github.com/lukkn/rocket_gui/assets/70594133/cd38ab22-2e14-4d90-b22c-e4e71df9ecbe)
The contents of the abort sequence file is displayed when uploaded. Executed commands are highlighted red.

