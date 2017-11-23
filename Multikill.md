# Description

Awards for building up chains of kills in quick succession (time in between kills customizable).

* 2 kills : Doublekill
* 2 kills : Doublekill
* 2 kills : Doublekill
set u_mk_message1 "^7!!!^1DOUBLEKILL!^7 > #killer#^7 < ^1DOUBLEKILL^7!!!"
set u_mk_message2 "^7!!!^1MULTIKILL!^7 > #killer#^7 < ^1MULTIKILL^7!!!"
set u_mk_message3 "^7!!!^1MEGAKILL!^7 > #killer#^7 < ^1MEGAKILL^7!!!"
set u_mk_message4 "^7!!!^1ULTRAKILL!^7 > #killer#^7 < ^1ULTRAKILL^7!!!"
set u_mk_message5 "^7!!!^1MONSTERKILL!^7 > #killer#^7 < ^1MONSTERKILL^7!!!"
set u_mk_message6 "^7!!!^1LUDICOUSKILL!^7 > #killer#^7 < ^1LUDICROUSKILL^7!!!"
set u_mk_message7 "^7!!!^1HOLYSHIT!^7 > #killer#^7 < ^1HOLYSHIT^7!!!"


# Configuration

### Enables / disable multikill.

Includes sounds when disabled.

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_multikill "1"``


### Print multikill messages and played sound to client if 1.

Clients can set their default with 'setu u_mkill 1' (or 0).

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_mk_msg_default "1"``


### Where to put the multikill msgs, see comment below.

See http://wolfwiki.anime.net/index.php/SendServerCommand for valid locations.

``set u_mk_msg_position "b 8"``


### Time in seconds between multikill (in seconds).

| Default value     
| -------------
| 6.5

``set u_mk_time "6.5"``


### Custom multikill messages.

Alias | Description
------------ | -------------
#killer# | killer's name

``set u_mk_message1 "^7!!!^1DOUBLEKILL!^7 > #killer#^7 < ^1DOUBLEKILL^7!!!"``

``set u_mk_message2 "^7!!!^1MULTIKILL!^7 > #killer#^7 < ^1MULTIKILL^7!!!"``

``set u_mk_message3 "^7!!!^1MEGAKILL!^7 > #killer#^7 < ^1MEGAKILL^7!!!"``

``set u_mk_message4 "^7!!!^1ULTRAKILL!^7 > #killer#^7 < ^1ULTRAKILL^7!!!"``

``set u_mk_message5 "^7!!!^1MONSTERKILL!^7 > #killer#^7 < ^1MONSTERKILL^7!!!"``

``set u_mk_message6 "^7!!!^1LUDICOUSKILL!^7 > #killer#^7 < ^1LUDICROUSKILL^7!!!"``

``set u_mk_message7 "^7!!!^1HOLYSHIT!^7 > #killer#^7 < ^1HOLYSHIT^7!!!"``


### Enable / disable multikill sounds.

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_mk_enable_sound "1"``


### Plays multikill sounds to the killer/victim only.

Requires Etpro 3.2.6 or higher!!!!!!!!!!!!!!!!!!!!

Valid values | Default value     
------------ | -------------
0 or 1 | 0

``set u_mk_noise_reduction "0"``


### Sound location of multikill sound.

``set u_mk_sound1 "sound/misc/doublekill.wav"``

``set u_mk_sound2 "sound/misc/multikill.wav"``

``set u_mk_sound3 "sound/misc/megakill.wav"``

``set u_mk_sound4 "sound/misc/ultrakill.wav"``

``set u_mk_sound5 "sound/misc/monsterkill.wav"``

``set u_mk_sound6 "sound/misc/ludicrouskill.wav"``

``set u_mk_sound7 "sound/misc/holyshit.wav"``