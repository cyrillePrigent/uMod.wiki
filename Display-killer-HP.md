# Description

When you are killed this feature will display a message telling you your killer's remaining HP.

# Additional command

Work only in players console :

**/killerhp [0-1]** : Enable / disable killer HP messages.

# Server configuration

### Enable / disable display killer HP module.

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_display_killer_hp "1"``

### Print killer HP messages and played sound to client if 1

Clients can set their default with 'setu u_killerhp 1' (or 0)

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_khp_msg_default "1"``

### Where to put the killer HP msgs, see comment below.

See https://github.com/cyrillePrigent/uMod/wiki/Position-of-module-Message for valid locations.

``set u_dt_msg_position "chat"``

# Client configuration

``setu u_killerhp 1`` : Enable (1) / disable (0) killer HP messages.