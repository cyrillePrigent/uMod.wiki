# Description

# Configuration

### Enable / disable revive spree module

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_revive_spree "1"``

### Set to 0 or 1, "0" disables announcing of revives.

Usually set to 0 because it influences game play too much.

This was just added for debugging.

``set u_announce_revives "0"``

### Color of announced revives.

``set u_revive_color "7"``

### Where to put the announced revive msgs, see comment below.

``set u_revive_pos "cpm"``

### See http://wolfwiki.anime.net/index.php/SendServerCommand for valid locations.

``set u_revive_spree_pos "b 8"``

### Color of spree messages.

``set u_revive_spree_color "8"``

### Set to 0 or 1, "0" disables multi/monster revives.

``set u_multi_revive "0"``

### Set to 1 or 0, "0" disables the msgs below.

``set u_multi_revive_announce "1"``

### DON'T set to 1 to enable, no sounds yet... SET TO 0 IF YOU DON'T HAVE SOUNDS FOR THIS

"sound/misc/multirevive.wav" / "sound/misc/monsterrevive.wav" are played if 'u_multi_revive_sound = 1' :o)

``set u_multi_revive_sound "0"``

### Where to put the announced multi revive msgs, see comment below.

``set u_multi_revive_pos "b 8"``

###  b 32 == cp (this info is for harle :o))

``set u_monster_revive_pos "b 32"``

### the %s below will be replaced by the player name.

``set u_multi_revive_msg "^7!!!! ^1Multirevive ^7> ^7%s ^7< ^1Multirevive^7 !!!!"``

### the %s below will be replaced by the player name.

``set u_monster_revive_msg "^7OMG,^1 MONSTER REVIVE ^7>>> ^7%s ^7<<< ^1MONSTER REVIVE^7 !!!!"``

### yes, very unlikely, but you can revive, die, get revived and do  another revive within 3 seconds....

hmm... probably it's worth a possible multi/monster revive if you manage to do that, so let the admin decide if it's honoured set to 1 to stop multi revives if medic dies.

``set u_multi_revive_without_death "0"``

### If 1: a revive of a tk'd team mate does not add a revive, but just sets the time of the last revive.

With this you can tk one, revive someone else, then the tk'd and another one with max 3 secs 

between each revive instead of max 3 seconds between two not tk'd players

If 0: time between reviving two not tk'd players is used

``set u_allow_tk_revive "1"``

### set to 1 to keep the last known nick a guid has, ... instead of the one seen the first time

``set u_record_last_nick "0"``

### in days

``set u_records_expire "90"``

###

``set u_save_awards "1"``

### enable/show users with most multi/monster revives

``set u_srv_record "1"``

### Revive spree amount

``set u_revivespree1_amount "5"``

``set u_revivespree2_amount "10"``

``set u_revivespree3_amount "15"``

``set u_revivespree4_amount "20"``

``set u_revivespree5_amount "25"``

``set u_revivespree6_amount "30"``

``set u_revivespree7_amount "35"``

### Custom revive spree messages

``set u_rs_message1 "is on a reviving spree"``

``set u_rs_message2 "really needs new syringes soon"``

``set u_rs_message3 "earned the bronze syringe"``

``set u_rs_message4 "earned the silver syringe"``

``set u_rs_message5 "earned the golden syringe"``

``set u_rs_message6 "is a god dressed in white"``

``set u_rs_message7 "just arrived from the 4077th M*A*S*H"``

### print rspree messages to client if 1 clients can set their default with 'setu v_rsprees 1' (or 0).

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_msg_default "1"``

### '\rsprees 1|0' to switch on / off the messages 
set u_msg_command "rsprees" 