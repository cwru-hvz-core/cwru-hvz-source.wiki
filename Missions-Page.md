The construct for managing missions. These should be pretty cut-and-dry: they only really need a couple actions. Missions should be able to be listed and shown.

[Mockup Here](http://dl.dropbox.com/u/80891/HvZ/missions.jpg)

## Controller Actions:
* `missions#list`: Shows past and upcoming missions in the current game. Missions should be links to their show method.
* `missions#show`: Shows information about a mission -- begin & end times, the objective, the result, etc...
* `missions#edit`: _(Admin Only)_ Allows an admin to change mission details. Additionally, admins should be able to go into a mission after it ends and put in mission attendance and assign points to all players.