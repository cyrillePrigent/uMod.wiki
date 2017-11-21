# Description

# Configuration

### Set Cursemod (bitflag) :

Value | Action | Bitflag note
------------ | ------------- | -------------
0 | Disabled | Nothing
1 | Mute           can be unmuted if they reconnect | Overrideable by next two options
2 | Timed mute     See mute time | Overrideable by next option
4 | Permanent mute Permanently mutes by IP address | Overrides timed & regular mute
8 | Slap player    like removes a small amount of hp from player | Overrideable by next two options
16 | Kill player    kills player but is still reviveable | Overrideable by next option
32 | GIB            makes player explode into pieces | Overrides Slap & Kill


The mute time for option 2 doubles each offense and is saved in a file along with permanent mutes.

``set u_cursemode "34"``