# Description
Notify to players when you get 3 kills with either panzerfaust or a rifle nade.

Flak monkey is reset if you get any other type of kill / teamkill / or if you die.

# Configuration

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

See http://wolfwiki.anime.net/index.php/SendServerCommand for valid locations.

``set u_fm_msg_position "b 8"``


### Custom flak monkey message.

Alias | Description   
------------- | -------------
#killer# | killer's name

``set u_fm_message "^7#killer# ^1got a flakmonkey!"``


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