# Description

Notify player when a player have amount of revive.

# Additional command

Work only in players console :

**/rsprees [0-1]** : Enable / disable revive spree messages.

# Server configuration

### Enable / disable revive spree module.

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_revive_spree "1"``

### Revive spree amount.

``set u_rs_amount1 "5"``

``set u_rs_amount2 "10"``

``set u_rs_amount3 "15"``

``set u_rs_amount4 "20"``

``set u_rs_amount5 "25"``

``set u_rs_amount6 "30"``

``set u_rs_amount7 "35"``

### Revive spree messages.

Alias | Description
------------ | -------------
#medic# | medic's name
#revive# | number of revive

``set u_rs_message1 "#medic# ^8is on a reviving spree (^7#revive#^8 revives in a row)"``

``set u_rs_message2 "#medic# ^8really needs new syringes soon (^7#revive#^8 revives in a row)"``

``set u_rs_message3 "#medic# ^8earned the bronze syringe (^7#revive#^8 revives in a row)"``

``set u_rs_message4 "#medic# ^8earned the silver syringe (^7#revive#^8 revives in a row)"``

``set u_rs_message5 "#medic# ^8earned the golden syringe (^7#revive#^8 revives in a row)"``

``set u_rs_message6 "#medic# ^8is a god dressed in white (^7#revive#^8 revives in a row)"``

``set u_rs_message7 "#medic# ^8just arrived from the 4077th M*A*S*H (^7#revive#^8 revives in a row)"``

### Revive spree ending messages.

Alias | Description
------------ | -------------
#medic# | medic's name
#revive# | number of revive
#killer#  | killer's name

Death by enemy.

``set u_rs_end_by_enemy "^7#killer# ^1ended ^7#medic#^1's revive spree! ^2(^7#revive#^2)"``

Death by selfkill.

``set u_rs_end_by_selfkill "^7#killer# ^1ended ^1his own revive spree by killing himself! ^2(^7#revive#^2)"``

Death by world.

``set u_rs_end_end_by_world "^7The world ^1ended ^7#medic#^1's revive spree! ^2(^7#revive#^2)"``

Teamkill.

``set u_rs_end_by_teamkill "^7#killer# ^1ended ^1his own revive spree! ^2(^7#revive#^2)"``

### Where to put the revive spree msgs, see comment below.

See https://github.com/cyrillePrigent/uMod/wiki/Position-of-module-Message for valid locations.

``set u_rs_position "chat"``

### Print revive spree messages to client if 1

clients can set their default with 'setu u_mrevive 1' (or 0).

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_rs_msg_default "1"``

### TO PUT IN PLAYER STATS MODULE

Enable/show users with most multi/monster revives.

``set u_srv_record "1"``

### TO PUT IN PLAYER STATS MODULE

Set to 1 to keep the last known nick a guid has, ... instead of the one seen the first time.

``set u_record_last_nick "0"``

### TO PUT IN PLAYER STATS MODULE

Delay before records expiration (in days).

``set u_records_expire "90"``

# Client configuration

``setu u_rspree 1`` : Enable (1) / disable (0) revive spree message.