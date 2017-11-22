# Description
Notify to players

# Configuration

### Enable / disable flak monkey.

Includes sounds when disabled.

Valid values are 1 or 0

Default value = 1

``set u_flakmonkey "1"``


### Print flak monkey messages and played sound to client if 1.

Clients can set their default with 'setu u_dspree 1' (or 0).

Valid values are 1 or 0

Default value = 1

``set u_fm_msg_default "1"``


### Where to put the flak monkey msgs, see comment below.

See http://wolfwiki.anime.net/index.php/SendServerCommand for valid locations.

``set u_fm_msg_position "b 8"``


### Custom flak monkey message.

Alias:

 #killer# - killer's name

``set u_fm_message "^7#killer# ^1got a flakmonkey!"``


### Enable / disable flak monkey sound.

Valid values are 1 or 0

Default value = 1

``set u_fm_enable_sound "1"``


### Plays flak monkey sounds to the killer/victim only.

Requires Etpro 3.2.6 or higher!!!!!!!!!!!!!!!!!!!!

Valid values are 1 or 0

Default value = 0

``set u_fm_noise_reduction "0"``


### Sound location of flak monkey sound.

``set u_fm_sound "sound/misc/flakmonkey.wav"``