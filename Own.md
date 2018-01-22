# Description

Player dies whenever they kill someone.

# Additional command

**!own [partname/id#]** : Own a player.

* [partname/id#] => Partial name (3+ characters required) or slot number.

**!own_stop [partname/id#]** : Remove player ownage.

* [partname/id#] => Partial name (3+ characters required) or slot number.

**!own_reset** : Reset all players ownage.

# Server configuration

### Enable / disable own module.

Valid values | Default value     
------------ | -------------
0 or 1 | 0

``set u_own "0"``