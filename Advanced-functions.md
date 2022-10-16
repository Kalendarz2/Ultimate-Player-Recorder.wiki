A collection of tutorials for creating advanced animations.

# Animated structures
TBD

# Synchronized animations
Some situations require recording multiple animations at the same time. If you want to create fighting or racing NPCs, animation synchronization comes in handy.

In order to synchronize 2 or more animations, you have to record a regular animation and execute a [sync event](https://github.com/Kalendarz2/Ultimate-Player-Recorder/wiki/Basics#custom-events) at the time you want your other animations to begin.

<img src="https://user-images.githubusercontent.com/46579611/196029510-0029a006-d7b0-4a25-bb01-cbe6ac6d3796.png" width=50%>

Then, start recording a new animation and set the [start trigger](https://github.com/Kalendarz2/Ultimate-Player-Recorder/wiki/Basics#start-trigger) setting to ``sync``. After signing the book, the recording will not start automatically. [Play your last animation](https://github.com/Kalendarz2/Ultimate-Player-Recorder/wiki/Basics#performing-an-animation) on any entity. When it executes a previously recorded sync event, recording of your new animation will begin.

<img src="https://user-images.githubusercontent.com/46579611/196029631-f76079d9-a7cf-4607-bfe1-53f9d8200a20.png" width=50%>

Your animations are now synchronized, however you still need to start them both at the same time. You can do it by using the events section in the editor.
Open your first animation (the one that executed the sync event) in the editor and find the frame with the event (purple particles should appear above the armor stand). While in the event editor, delete the ``sync event`` and add a new command. You can start the animation however you want, but in most cases this command will be sufficient:
```
scoreboard players set <Your entity> animation <ID of your second animation>
```

<img src="https://user-images.githubusercontent.com/46579611/196029765-e47b26d1-5a5d-443f-89d2-3ac6844441be.png" width=50%>

If you have recorded multiple animation with the same sync event, duplicate this command for each subsequent animation. To play your animations, summon an entity for each animation and play only the first one recorded. If you have set everything up correctly, the rest should play automatically.

An example of 2 synchronized animations [(alpha 0.6 teaser)](https://user-images.githubusercontent.com/46579611/196029857-0dc0ec95-77a5-4019-afb2-d506b029ffa8.mp4)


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

### Deleting an animation
To delete an animation, use the following commands:
```
scoreboard players set $id rc_id <Your ID>
function rc:api/delete
```
To remove all available animations, set the ``rc_id`` scoreboard to a negative number.
