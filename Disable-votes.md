# Description

# Configuration

### Disables votes after a specified length of time.

Valid values | Default value     
------------ | -------------
0 or 1 | 0

``set u_disablevotes "0"``


### Mode at witch the specified disable time will be selected.
Value | Description
------------ | -------------
1 | Number of minutes before game ends
2 | Percent of game time passed before votes are disabled
3 | Number of minutes after game has started

Valid values | Default value     
------------ | -------------
1 - 3 | 2

``set u_dvmode "2"``


### See u_dvmode above.

| Default value     
| -------------
| 90

``set u_dvtime "90"``