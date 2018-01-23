# Description

Display a message if uneven teams are detected. After 3 messages, a command (if defined) is executed or display a 4th message.

# Server configuration

### Enabled / disabled uneven team module.

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_uneven_team "1"``


### Player difference from which messages are displayed.

``set u_ut_teams_difference "3"``


### Messages

This is the first displayed warning, if uneven teams are detected.

``set k_ut_message1 "^1Mhhh. Teams look pretty uneven... ^1Better ^1have ^1a ^1look!"``


This is the second warning. It will be displayed 30 seconds, after the first warning has been displayed. This is the last warning before the escalation command (gets executed on warning 3).

``set u_ut_message2 "^1Teams still look pretty uneven... ^1Better ^1have ^1a ^1look!"``


This is the third warning and gets displayed right after the escalation command (if there is a escalation command set).

``set u_ut_message3 "^1Teams look pretty uneven... ^1Please ^1even ^1up ^1teams!"``


This is the last messages, that will be repeated every 30 seconds, if teams won't be even.

**Note**: This warning will not be reached, if your escalation command is a shuffle (like shuffle_teams or ref shuffleteamsxp_norestart).

``set u_ut_message4 "^1Teams still look pretty uneven... ^1Please ^1someone ^1even ^1teams!"``


### Uneven teams escalation command (after 60 seconds uneven teams).

**Note**: This command is executed right before the 3 warning.

``set u_ut_escalation_cmd ""``


### Where to put the uneven team msgs, see comment below.

See https://github.com/cyrillePrigent/uMod/wiki/Position-of-module-Message for valid locations.

``set u_ut_msg_position "cp"``