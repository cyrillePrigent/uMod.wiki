# Description

Displays a global message in chat displaying who got the last kill of the match.

# Server configuration

### Enable / disable last blood module.

Valid values | Default value     
------------ | -------------
0 or 1 | 1

``set u_last_blood "1"``


### Custom last blood message.

Alias | Description   
------------ | -------------
#killer# | killer's name

``set u_lb_message "^2Last kill of the match goes to ^7#killer#^7"``