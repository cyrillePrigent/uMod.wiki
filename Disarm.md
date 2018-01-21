# Description

Removes all ammo from weaponbanks, players left with knife and syringe/pliers only.

# Additional command

**!disarm [partname/id#]** : Disarm a player.

* [partname/id#] => Partial name (3+ characters required) or slot number.

**!rearm [partname/id#]** : Rearm a player.

* [partname/id#] => Partial name (3+ characters required) or slot number.

**!disarm_reset** : Rearm all player disarmed.

# Server configuration

### Enable / disable disarm module.

Valid values | Default value     
------------ | -------------
0 or 1 | 0

``set u_disarm "0"``