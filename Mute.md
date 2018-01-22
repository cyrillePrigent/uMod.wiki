# Description

Mute management.

# Additional command

**!mute [partname/id#]** : Mute a player. 

* [partname/id#] => Partial name (3+ characters required) or slot number.

**!pmute [partname/id#]** : Mute permanently a player.

* [partname/id#] => Partial name (3+ characters required) or slot number.

**!unmute [partname/id#]** : Remove mute of player.

* [partname/id#] => Partial name (3+ characters required) or slot number.

# Server configuration

### Enable / disable mute module.

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_mute_module "1"``