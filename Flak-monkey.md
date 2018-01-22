# Description
Notify to players when you get 3 kills with either panzerfaust or a rifle nade.

Flak monkey is reset if you get any other type of kill / teamkill / or if you die.

# Additional command

Work only in players console :

**/fmonkey [0-1]** : Enable / disable flak monkey message and sound.

# Server configuration

### Enable / disable flak monkey.

Includes sounds when disabled.

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_flak_monkey "1"``


### Print flak monkey messages and played sound to client if 1.

Clients can set their default with 'setu u_fmonkey 1' (or 0).

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_fm_msg_default "1"``


### Where to put the flak monkey msgs, see comment below.

See https://github.com/cyrillePrigent/uMod/wiki/Position-of-module-Message for valid locations.

``set u_fm_msg_position "chat"``


### Custom flak monkey message.

Alias | Description   
------------- | -------------
#killer# | killer's name

``set u_fm_message "^7#killer# ^1got a flak monkey!"``


### Enable / disable flak monkey sound.

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_fm_enable_sound "1"``


### Plays flak monkey sounds to the killer/victim only.

Requires Etpro 3.2.6 or higher!!!!!!!!!!!!!!!!!!!!

Valid values | Default value     
------------ | -------------
0 or 1 | 0

``set u_fm_noise_reduction "0"``


### Sound location of flak monkey sound.

``set u_fm_sound "sound/misc/flakmonkey.wav"``

# Client configuration

``setu u_fmonkey 1`` : Enable (1) / disable (0) flak monkey messages and sound.