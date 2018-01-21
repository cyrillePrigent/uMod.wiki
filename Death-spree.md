# Description

Notify player when a player have amount of deaths.

# Additional command

Work only in players console :

**/dspree [0-1]** : Enable / disable death spree messages and sound.

# Server configuration

### Enable / disable death spree module.

Includes sounds when disabled.

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_death_spree "1"``


### Death spree amount.

``set u_ds_amount1 "10"``

``set u_ds_amount2 "15"``

``set u_ds_amount3 "20"``


### Print death spree messages and played sound to client if 1.

Clients can set their default with 'setu u_dspree 1' (or 0).

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_ds_msg_default "1"``


### Where to put the death sprees msgs, see comment below.

See https://github.com/cyrillePrigent/uMod/wiki/Position-of-module-Message for valid locations.

``set u_ds_msg_position "chat"``


### Custom death spree messages.

Alias | Description    
------------ | -------------
 #victim# | victim's name
 #deaths# | number of deaths

``set u_ds_message1 "^7#victim# ^7seems to be having a bad day! (^1#deaths#^7)"``

``set u_ds_message2 "^7#victim# ^7is on the way to getting ^3victim^7 of the day! (^1#deaths#^7)"``

``set u_ds_message3 "^7#victim# ^7is getting his ass kicked! (^1#deaths#^7)"``


### Enable / disable death spree sounds.

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_ds_enable_sound "1"``


### Plays death spree sounds to the killer/victim only.

Requires Etpro 3.2.6 or higher!!!!!!!!!!!!!!!!!!!!

Valid values | Default value     
------------ | -------------
0 or 1 | 0

``set u_ds_noise_reduction "0"``


### Sound location of death spree sound.

**NOTE** : Death spree sound are optional.

``set u_ds_sound1 "sound/misc/humiliation.wav"``

``set u_ds_sound2 "sound/misc/humiliation.wav"``

``set u_ds_sound3 "sound/misc/humiliation.wav"``

Number of death spree is infinite.

Set a new u_ds_amountX, u_ds_messageX and u_ds_soundX to add new death spree.

X must be a integer, number list must be incremental.

# Client configuration

``setu u_dspree 1`` : Enable (1) / disable (0) death spree messages and sound.