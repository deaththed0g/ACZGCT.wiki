# Hangar

### Activation

While inside a hangar (selecting a plane) activate the camera by clicking on the **Hangar** script. Both the game and Cheat Engine (CE) might freeze for a few moments. If activating the script while the emulator is paused, the script will not activate until the emulation is resumed.
If the script activation was successful, the HUD covering the screen will disappear and the camera will stop moving around the aircraft. If you activated the script while using the **DISPLAY** mode enabled the HUD will also disappear then be able to move the camera.

On activation, the script will create the following entries on CE's address list field under the **[CAMERA] HANGAR FREECAM** header:

```
+ [CAMERA] HANGAR FREECAM
┃
┣ - + Current camera coordinates
┃   ┃
┃   ┣ X coordinate
┃   ┣ Z coordinate
┃   ┣ Y coordinate
┃   ┣ Pitch
┃   ┣ Yaw
┃   ┗ Roll
┃
┣ - + Coordinate sets
┃   ┃
┃   ┣ Current coordinate set ID
┃   ┃
┃   ┣ - + [ID 0] VALAIS
┃   ┃   ┃
┃   ┃   ┣ Player object position
┃   ┃   ┗ SpW/Wingman object position
┃   ┃
┃   ┣ - + [ID 1] HEIERLARK
┃   ┃   ┃
┃   ┃   ┣ Player object position
┃   ┃   ┗ SpW/Wingman object position
┃   ┃
┃   ┃ - + [ID 2] KIRWIN ISLAND
┃   ┃    ┃
┃   ┃    ┣ Player object position
┃   ┃    ┗ SpW/Wingman object position
┃   ┃
┃   ┗ - + [ID 3] VALAIS SP
┃       ┃
┃       ┣ Player object position
┃       ┣ SpW/Wingman object position
┃       ┗ Aircraft rotation value
┃
┣ - + Aircraft animation flag
┃   ┃
┃   ┣ Player
┃   ┗ Wingman
┃
┗ Ground reflection effect
```

### How to use

- **Controls**

|**KEY**|**ACTION**[*]
|-|---------------
|W| Move camera up
|S| Move camera down
|A| Move camera to the left
|D| Move camera to the right
|Q| Move camera backwards
|E| Move camera forwards

|**KEY**|**ACTION**
|-|---------------
|NUMPAD 5| Camera pitch up
|NUMPAD 2| Camera pitch down
|NUMPAD 1| Camera yaw left
|NUMPAD 3| Camera yaw right
|NUMPAD 4| Camera roll left
|NUMPAD 6| Camera roll right

|**KEY**|**ACTION**
|-|---------------
|NUMPAD 7| Reset camera position
|NUMPAD 9| Reset camera axis
|NUMPAD +| Increase camera movement speed
|NUMPAD -| Decrease camera movement speed
|SPACEBAR| Reset camera position, axis, object placement and screen projection

[*] The directional movement keys will not follow the orientation of the camera.

### Current camera coordinates

Displays the current X/Z/Y coordinates and pitch/yaw/roll values of the camera. These values will be updated when moving the camera around but you can also double-click on them to modify them.

### Coordinate sets

Will display the coordinates and sets used by the game to place your and your wingman's aircraft and SpW 3D models in a hangar.

#### Current coordinate set ID

The ID of the coordinates set being currently used. There are four sets in total, one for each hangar available in the game.

|**VALUE**|**HANGAR COORDINATE SET**
|-|---------------
|0| Valais
|1| Heierlark
|2| Kirwin Island (VS mode)
|3| Valais (SP)

By editing the value of this record, you can swap coordinates sets. For example, if you are in the Valais AFB's hangar (ID 0) and change this value to 2, the aircraft and SpW's 3D models will be repositioned to match their placement in the Kirwin Island hangar.

**Notes**

- **Putting any other value than 0 to 3 will cause the 3D models of the aircraft/SpW and the hangar lights to disappear.**

#### Player/wingman object position

Displays the current position of the 3D models used by the aircraft and its SpW.

The position of your SpW object as well the wingman's aircraft and SpW _are relative to yours_: if you change the position of your aircraft, your SPW and the wingman and its SpW will also move accordingly.

**Notes**

- _The movement for all 3D objects is limited to a single axis._

- If entering a hangar alone (as in FREE FLIGHT mode), the **SpW/Wingman object position** record will be used to display the coordinates of your aircraft's SpW object.

#### Aircraft rotation value

If you activated the hangar freecam script in the special variant of the Valais AFB hangar (the one decorated with ustian flags) or setting the value of the **Current coordinate set ID** record to 3, you can rotate the 3D models of the aircraft and SpW on their own yaw axes.

### Aircraft animation flag

Plays the animation of the aircraft in the hangar. If the **[ACZGCT] Force maximum LoD for hangar objects** cheat is enabled, you can also modify the animation flag of your wingman's aircraft.

|**VALUE**|**EFFECT**
|-|---------------
|0| Play animation, ends with the aircraft's canopy open.
|1| Play animation, ends with the aircraft's canopy closed.
|2| The game sets this value once the animation is done playing.

**Notes**

- While on the **Deploy with this selection?** screen, if attempting to change the value of the Player's aircraft animation flag it will be reverted back to 2.

## Ground reflection effect

Editing this value will force the game to show a duplicate of the 3D models of the aircraft and its SpW present below their position and under the hangar's ground, simulating said effect.

|**VALUE**|**EFFECT**
|-|---------------
|0| Reflection disabled
|1| Reflection enabled

**Notes**

- Can cause FPS drops if your SpW and your wingman and its SpW are also present in the hangar, while the **[cheat]** cheat is also active.

- Editing this value while the **[ACZGCT] Force maximum LoD for hangar objects** is not active will cause the SpW models to show a set of landing gears under the bottom and the top of it. What causes this glitch is still unknown.

----
#### Examples:

- Object coordinates manipulation

![aczGCET_img01a](https://github.com/user-attachments/assets/70677692-0945-4a9e-8d3a-7c30799d142c)
![aczGCET_img01b](https://github.com/user-attachments/assets/e6f74f01-532b-4c47-98d3-48bc42092ef6)
![aczGCET_img01c](https://github.com/user-attachments/assets/0b00c8e2-ca6a-4e5f-b2f6-fe63254cf68a)

- Reflection flag enabled.

![aczGCET_img01e](https://github.com/user-attachments/assets/20ac214a-6edb-4bbc-a2b4-3dc428244cac)

- Glitched landing gear spawning on top and bottom of the SpWs if enabling the reflection effect while the **[ACZGCT] Force maximum LoD for hangar objects** isn't active.

![aczGCET_img01g](https://github.com/user-attachments/assets/26ce822b-61a2-42df-bd45-48e1b783618c)

----

# Gameplay

### Activation

While in a mission, click on the **Gameplay** script to activate the free camera mode. The game and CE might freeze for a few moments. If the activation was successful, the game will resume in a paused state and the HUD elements will be made invisible. If activating the script while the emulator is paused, the script will not activate until the emulation is resumed.

On activation, the script will create the following entries on CE's GUI under the **[CAMERA] GAMEPLAY FREECAM** header. The script controls and memory records created will depend of the camera view selected at the moment of activation.

```
+ [CAMERA] GAMEPLAY FREECAM
┃
┣ - HUD visibility
┃
┣ - + Current camera coordinates
┃   ┃
┃   ┣ X Coordinate
┃   ┣ Y Coordinate
┃   ┣ Z Coordinate
┃   ┣ X Coordinate (anchor) //(if using third-person view)
┃   ┣ Y Coordinate (anchor) //(if using third-person view)
┃   ┣ Z Coordinate (anchor) //(if using third-person view)
┃   ┣ Pitch
┃   ┣ Yaw
┃   ┗ Roll
┃
┗ - + Lighting values
    ┃
    ┣ Source light intensity (Player)
    ┣ Source light intensity (Wingman/NPC)
    ┗ Ambient source light intensity
```

### How to use

- **Controls**

|**KEY**|**ACTION [1]**
|-|---------------
|W| Move camera up
|S| Move camera down
|A| Move camera to the left
|D| Move camera to the right
|Q| Move camera backwards
|E| Move camera forwards

[1] The directional movement keys will not follow the orientation of the camera.

|**KEY**|**ACTION [2][3]**
|-|---------------
|I| Move camera (anchor) up
|K| Move camera (anchor) down
|J| Move camera (anchor) to the left
|L| Move camera (anchor) to the right
|U| Move camera (anchor) backwards
|O| Move camera (anchor) forwards

[2] The entries labeled with the **(anchor)** tag will move the point of origin of the camera.

[3] Only available when activating the script while using the third-person camera view.

|**KEY**|**ACTION**
|-|---------------
|NUMPAD 5| Camera pitch up
|NUMPAD 2| Camera pitch down
|NUMPAD 1| Camera yaw left
|NUMPAD 3| Camera yaw right
|NUMPAD 4| Camera roll left
|NUMPAD 6| Camera roll right

|**KEY**|**ACTION**
|-|---------------
|NUMPAD 7| Reset camera position
|NUMPAD 8| Reset camera axis
|NUMPAD 9| Reset object placement
|NUMPAD +| Increase camera movement speed
|NUMPAD -| Decrease camera movement speed
|NUMBER KEY 1| Switch focus on previous entity [4]
|NUMBER KEY 2| Switch focus on next entity [4]
|SPACEBAR| Reset camera position, axis, screen projection and lighting values

[4] Only available when activating the script while using HUD camera view.

### HUD visibility

Edit this value to change the HUD's visibility.

|**VALUE**|**EFFECT**
|-|---------------
|0| invisible
|1| Visible

### Current camera coordinates

Displays the current position of the camera. The entries labeled **"(anchor)"** will only appear if the script was activated while using the third-person camera view only. These values will be updated when moving the camera around but you can also double-click on them to modify them.

### "Entity viewer" mode

Activating the script while using the HUD camera view will enable a "entity viewer". In this mode the camera will be placed at 3/4 top view of an entity by default and you will be able to move the camera around it.

### Lighting values

You can change the intensity of a scene's light sources, affecting the brightness of the interactable 3D objects in them. If you are using the **EXTENDED MODIFICATIONS** script, you might notice that your aircraft becomes darker when it activates due to changes in the position of the light source. With these, you can restore some of the brightness back.

#### Source light intensity (Player)/(Wingman/NPC)

Changes the intensity of the light sources in the current scene, which affects all entities. **The higher the values are, the brighter the objects will become.**

#### Ambient source light intensity

Affects the overall brightness of all entities in the current scene. **Lower values will increase the brightness, while higher ones will decrease it.**

#### Notes

- When using the third-person camera view, moving the camera way too close to your aircraft will cause it to deform. To fix this glitch just reset the camera's position or move it away from your aircraft.

- Moving the camera while holding the "Decrease camera movement speed" key down until the speed value is at its minimum will invert the movement direction. Just release that key to restore the original movement direction again.

- When using the "entity viewer" mode, cycling between entities will sometimes make the camera focus into "empty space" or be placed under the ground. If this is the case, keep holding the number keys 1/2 to skip them.

  The reason for this is that you are looking at entities that are not yet activated and waiting to spawn if some conditions are met or are entities used as either object spawners or as "sensors" and do not have a 3D model assigned.

- Due to the size of some entities the camera might clip inside them. Zoom the camera out to get a better view.

- The light source modifiers will _only_ affect objects that can be interacted with (target-able ones). Terrain geometry and some objects will be not affected.

****

## Adjust third person camera distance

Lets you adjust the distance between the camera and your aircraft.

### Activation

While in a sortie/mission, click on the **Adjust third person camera distance** script to activate it.

### How to use

|**KEY**|**ACTION**
|-|---------------
|NUMPAD +| Increase camera distance
|NUMPAD -| Reduce camera distance
|NUMPAD 0| Reset camera position

### Notes

- The minimum distance possible that the camera can be set to is the default distance between the Player's aircraft and the camera.

- The script will keep working even if you switch to COCKPIT/HUD camera view.

****

## Camera distortion

Lets you adjust the screen projection of the camera creating a pincushion/barrel distortion effect.

### Activation

Can be used as long the **Hangar** or **Gameplay** scripts are active.

### How to use

|**KEY**|**ACTION**
|-|---------------
|UP ARROW KEY| Distort screen projection towards the "pincushion" effect
|DOWN ARROW KEY| Distort screen projection towards the "barrel" effect
|LEFT ARROW KEY| Reset screen projection

### Notes

- **This function is very unstable and can potentially lead to game and emulator crashes!.** When distorting the camera towards a "pincushion" effect the performance will drop as more objects are rendered in the scene to the point of making the game/emulator crash. The chances of game crashes is further increased by scripts like the **Extended modifications** and **Particle emitter modifier** ones are active, as well if LoD-increasing cheats in the PNACH file provided are also active.

  While the script will limit the distortion amount that can be applied to prevent this issue, it's also recommended to use the environment and particle emitter modifier scripts with precaution and make sure the scene is not filled with too many objects.

- The dynamic shadow cast on the plane will be removed when using the "entity viewer" mode. The reason for this is that the shadow will graphically glitch when adjusting the camera's geometric perspective. It will be restored as soon this script or the **Gameplay** one are disabled.

****