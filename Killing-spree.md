# Description

Notify player when a player have amount of kills.

# Additional command

Work only in players console :

**/kspree [0-1]** : Enable / disable killing spree messages and sound.

# Server configuration

### Enable / disable killing sprees.

Includes sounds when disabled.

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_killing_spree "1"``

### Saves the longest killing spree record to a file and displays message at end of each round that displays the current spree record.

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_ks_record "1"``

### Killing spree amount.

``set u_ks_amount1 "5"``

``set u_ks_amount2 "10"``

``set u_ks_amount3 "15"``

``set u_ks_amount4 "20"``

``set u_ks_amount5 "25"``

``set u_ks_amount6 "30"``


### Print killing spree messages and played sound to client if 1.

Clients can set their default with 'setu u_kspree 1' (or 0).

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_ks_msg_default "1"``


### Where to put the killing spree msgs, see comment below.

See https://github.com/cyrillePrigent/uMod/wiki/Position-of-module-Message for valid locations.

``set u_ks_msg_position "chat"``


### Custom killing spree messages.

Alias | Description   
------------ | -------------
#killer# | killer's name
#kills# | number of kills

``set u_ks_message1 "^7#killer# ^1is on a killing spree! ^2(^1#kills#^2)"``

``set u_ks_message2 "^7#killer# ^1is on a rampage! ^2(^1#kills#^2)"``

``set u_ks_message3 "^7#killer# ^1is dominating! ^2(^1#kills#^2)"``

``set u_ks_message4 "^7#killer# ^1is unstopable! ^2(^1#kills#^2)"``

``set u_ks_message5 "^7#killer# ^1is godlike! ^2(^1#kills#^2)"``

``set u_ks_message6 "^7#killer# ^1is wicked sick! ^2(^1#kills#^2)"``


### Killing spree ending messages.

Alias | Description   
------------ | -------------
#killer# | killer's name
#kills# | number of kills
#victim# | victim's name

Death by enemy.

``set u_ks_end_message1 "^7#killer# ^1ended ^7#victim#^1's Killing spree! ^2(^7#kills#^2)"``

Death by self kill.

``set u_ks_end_message2 "^7#killer# ^1ended ^1his own Killing spree by killing himself! ^2(^7#kills#^2)"``

Death by world.

``set u_ks_end_message3 "^7The world ^1ended ^7#victim#^1's Killing spree! ^2(^7#kills#^2)"``

// Teamkill.
``set u_end_message4 "^7#killer# ^1ended ^1his own Killing spree! ^2(^7#kills#^2)"``


### Enable / disable killing spree sounds.

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_ks_enable_sound "1"``


### Plays killing spree sounds to the killer/victim only.

Requires Etpro 3.2.6 or higher!!!!!!!!!!!!!!!!!!!!

Valid values | Default value     
------------ | -------------
0 or 1 | 0

``set u_ks_noise_reduction "0"``


### Sound location of killing spree sound.

**NOTE** : Killing spree sound are optional.

``set u_ks_sound1 "sound/misc/killingspree.wav"``

``set u_ks_sound2 "sound/misc/rampage.wav"``

``set u_ks_sound3 "sound/misc/dominating.wav"``

``set u_ks_sound4 "sound/misc/unstoppable.wav"``

``set u_ks_sound5 "sound/misc/godlike.wav"``

``set u_ks_sound6 "sound/misc/wickedsick.wav"``

Number of killing spree is infinite.

Set a new u_ks_amountX, u_ks_messageX and u_ks_soundX to add new killing spree.

X must be a integer, number list must be incremental.

# Client configuration

``setu u_kspree 1`` : Enable (1) / disable (0) killing spree messages and sound.