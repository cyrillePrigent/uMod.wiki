# Description

Kickes excessive teamkillers.
Everyone start with a tk index of 0 and will increase or decrease by a certain number of points depending on the type of weapon used.

Action | Point
------ | -----
 Grenade, panzer, mg42, riflenade, or mortar | -0.75
 Airstrike or Artillery | -0.5
 Mines or Dynamite | -0
 All other weapons | -1
 No teamkills or Revives | +1

Offenders will be warned prior to being kicked via message.

# Server configuration

### Enable / disable teamkill restriction.

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_teamkill_restriction "1"``


### Upper most limit for teamkill restriction.

| Default value
| -------------
| 3 (recomended)

``set u_tk_limit_high "3"``


### Lower most limit for teamkill restriction.

| Default value     
| -------------
| -3 (recomended)

``set u_tk_limit_low "-3"``


### Admin levels at or above specified.

Level value will be immune to the teamkill restriction.

| Default value     
| -------------
| 3

``set u_tk_protect "3"``