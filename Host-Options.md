The following options can be set by the user in the `hostconfig.uaetemp` file, to tailor the created configuration file to their personal requirements.


## Controller / Input Related
### controller_1

Allows the user to select which input will be used as the primary Amiga input device - i.e. Joystick in Port 1 (normal joystick games). If `controller_mouse` (see below) is set to the same device, then Port 1 device will be set to the value of `controller_2` for mouse games.

- default value: `joy1`
- syntax example:  `controller_1 = joy2`

### controller_2

- See [controller_1](https://github.com/HoraceAndTheSpider/UAEConfigMaker/wiki/_new#controller_1) 

### controller_3

- See [controller_1](https://github.com/HoraceAndTheSpider/UAEConfigMaker/wiki/_new#controller_1) 

### controller_4

- See [controller_1](https://github.com/HoraceAndTheSpider/UAEConfigMaker/wiki/_new#controller_1) 


### key_for_quit

Select which keyboard key is to be used for quiting the Emulator

- default value: `None`
- syntax example:  `key_for_quit = 200`

### key_for_menu

Select which keyboard key is to be used for entering the Emulator menu

- default value: `293` (F12)
- syntax example:  `key_for_quit = 293`

### retroarch_quit
default value: True

## retroarch_menu
default value: True

## retroarch_reset
default value: False 

## Universal Amiberry Settings

### joymouse_deadzone
default value: 33

### stereo_seperation
default value: 7

### gfx_correct_aspect
default value: False

### gfx_framerate
default value: False


## UAE Config Maker Scan Settings

NOTE: hostconfig settings will take precedence over settings included as command-line arguments.

### scandir

### ignore_output_path

### no_update

### force_config_overwrite

### force_paths

### whdload_update

### create_autostartup

### no_filename_spaces

### rom_path
