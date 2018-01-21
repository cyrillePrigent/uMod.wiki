# Description

Birthday announcements.

# Additional command

**!addbirthday [name] [birthday] [guid]** : Add a new birthday in database.

* [name] => Player name
* [birthday] => Birthday date format is dd-mm-yyyy
* [guid] => Player guid (optional)

**!removebirthday [name]** : Remove a birthday from database.

* [name] => Player name

# Server configuration

### Enable / disable birthday module.

Valid values | Default value
------------ | -------------
0 or 1 | 0

``set u_birthday "0"``