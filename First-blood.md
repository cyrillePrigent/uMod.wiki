### This cvar enables or disables firstblood.

Includes sounds when disabled.

Valid values are 1 or 0

Default value = 1

``set u_firstblood "1"``


### Print firstblood messages and played sound to client if 1.

Clients can set their default with 'setu u_fblood 1' (or 0).

Valid values are 1 or 0

Default value = 1

``set u_fb_msg_default "1"``


### Where to put the firstblood msgs, see comment below

See http://wolfwiki.anime.net/index.php/SendServerCommand for valid locations

``set u_fb_msg_position "cp"``


### Custom Firstblood message

Alias:

 #killer# - killer's name

``set u_fb_message "^7#killer# ^1drew ^1first ^1BLOOD ^1!^7"``


### This cvar enables or disables the firstblood sound

Valid values are 1 or 0

Default value = 1

``set u_fb_enable_sound "1"``


### Plays firstblood sounds to the killer/victim only

Requires Etpro 3.2.6 or higher!!!!!!!!!!!!!!!!!!!!

Valid values are 1 or 0

Default value = 0

``set u_fb_noise_reduction "0"``

// Sound location of first blood sound
set u_fb_sound "sound/misc/firstblood.wav"