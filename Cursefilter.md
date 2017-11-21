# Description

# Configuration

### Set Cursemod (bitflag) :

Value | Action | Note
------------ | ------------- | -------------
0 | Disabled | Nothing
1 | Mute           can be unmuted if they reconnect | OVERRIDEABLE BY NEXT TWO OPTIONS
2 | Timed mute     See mute time | OVERRIDEABLE BY NEXT OPTION
4 | Permanent mute Permanently mutes by IP address | OVERRIDES TIMED AND REGULAR MUTE
8 | Slap player    like removes a small amount of hp from player | OVERRIDEABLE BY NEXT TWO OPTIONS
16 | Kill player    kills player but is still reviveable | OVERRIDEABLE BY NEXT OPTION
32 | GIB            makes player explode into pieces | OVERRIDES SLAP AND KILL


The mute time for option 2 doubles each offense and is saved in a file along with permanent mutes.

``set u_cursemode "34"``