All the basic features of this datapack.

# Recording an animation
To record an animation, use the ``/trigger record`` command or enter the menu using ``/trigger menu`` and select ``Record.`` After typing the command, you should receive a settings book and a second one, alloowing you to set the name of the animation.


<img src="https://user-images.githubusercontent.com/46579611/191353931-197fed07-f3a8-4323-801c-6aabb39e0191.png" width=50%>


By default, recording will start when you sign the book. Bossbar indicates the number of frames of an animation, and purple particles mark where the 
recording has started. 

<img src="https://user-images.githubusercontent.com/46579611/191354733-a012d273-9e59-47fa-83b9-e8b078b47db6.png" width=50%>

To stop recording, type ``/trigger record`` again or use the carrot on a stick.

# Performing an animation
MovementPlay datapack is required to play animations. There are 2 basic ways to perform an animation on the selected entity.
1. by giving it an item containing the animation data. To get one, use the ``/trigger item set <Animation ID>`` command or select this option from the menu. After throwing the item on the entity, it should start performing the animation.
2. By setting the ``animation`` scoreboard to match the id of your animation. You can see a list of all animation id's in the menu.

An ongoing animation can be stopped by giving the ``stop`` tag, and ended by setting the scoreboard to 0. You can also adjust the speed of the animation by changing the ``speed`` scoreboard. The default value is 2 (normal speed) and can be set to 0 (0.25), 1 (0.5), 3 (2) and 4 (4).

# Delete
To delete an animation, use the ``/trigger delete set <Animation ID>`` command or select this option from the menu. **A deleted animation cannot be restored**. Due to the limitations of Minecraft commands, if you have recorded a lot of long animations, deletion may take a while. Using the ``/trigger delete set -1`` command or selecting delete all from the menu will irreversibly delete all existing animations.

# Transferring animations
You can transfer your animations between Minecraft worlds using Import function. Get an item containing the animation with the command ``/trigger item set <Animation ID>`` and save it in the custom quickbars tab. Then, while holding the item in your hand, use the ``/trigger import`` command to add it to the list of animations available in your other world.

# Animation settings
Once you start recording, you will receive a settings book that allows you to customize the parameters and events that will be recorded.

<img src="https://user-images.githubusercontent.com/46579611/191364219-da33bae8-5f60-46d9-9444-837813b32fbf.png" width=50%>

### Loop animation
If true, the animation will loop until it is disabled. If you want to make a properly looped animation, you should stop the recording in the same position where the recording started, or modify it in the editor.

### Relative position
If true, the animation will be played relative to the entity's initial position. This means that the animation can be played at a different location than it was recorded. This option allows you to play the same animation without overlapping on several entities at the same time.
