A collection of tutorials for creating advanced animations.

# Animated structures
TBD

# Synchronized animations
TBD

# Timer commands
TBD

# Custom pathfinding
TBD

# NPC dialogues
TBD

# API
The datapack includes tools for map makers to automatically perform some of the built-in functions and record dynamic animations while playing the map. API can be used to record player's movement path in racing maps, create security cameras showing the player in the past, record mobs during battles, save and playback player builds, and much more.

To receive debug info related to API mode, give yourself the ``rc_debug`` tag. After completing a map that uses this feature, do not delete the  ``MovementRecord`` datapack, but use the command ``/function rc:api/enable``. This will disable all trigger commands and notifications, thereby hiding the existence of the datapack from the player.

### Check id
You can check if a given ID is occupied using:
```
scoreboard players set $id rc_id <Your ID>
function rc:api/check_id
```
This function will return a value on the fake player ``$id_out rc_id`` of 0, if the ID is free, and 1 if in use. For example:
```
scoreboard players set $id rc_id 4
function rc:api/check_id
execute if score $id_out rc_id matches 1 run say Id 4 is occupied
```

### Delete an animation
To delete an animation, use the following commands:
```
scoreboard players set $id rc_id <Your ID>
function rc:api/delete
```
To remove all available animations, set the ``rc_id`` scoreboard to a negative number.
