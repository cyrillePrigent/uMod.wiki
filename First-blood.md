# Description

Notify to players when the first player is killed.

# Additional command

Work only in players console :

**/fblood [0-1]** : Enable / disable first blood message and sound.

# Server configuration

### Enables / disable first blood module.

Includes sounds when disabled.

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_first_blood "1"``


### Print first blood messages and played sound to client if 1.

Clients can set their default with 'setu u_fblood 1' (or 0).

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_fb_msg_default "1"``


### Where to put the first blood msgs, see comment below.

See https://github.com/cyrillePrigent/uMod/wiki/Position-of-module-Message for valid locations

``set u_fb_msg_position "cp"``


### Custom first blood message.

Alias | Description   
------------- | -------------
#killer# | killer's name

``set u_fb_message "^7#killer# ^1drew ^1first ^1BLOOD ^1!^7"``


### Enable / disable the first blood sound.

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_fb_enable_sound "1"``


### Plays first blood sounds to the killer/victim only.

Requires Etpro 3.2.6 or higher!!!!!!!!!!!!!!!!!!!!

Valid values | Default value     
------------ | -------------
0 or 1 | 0

``set u_fb_noise_reduction "0"``

### Sound location of first blood sound.

``set u_fb_sound "sound/misc/firstblood.wav"``

# Client configuration

``setu u_fblood 1`` : Enable (1) / disable (0) first blood message and sound.