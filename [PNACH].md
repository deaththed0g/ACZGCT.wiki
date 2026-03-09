## Cheat list

### **GAMEPLAY** script camera codes

Needed for the **GAMEPLAY** script camera in order to enable the freecam during missions. Unintended side-effects of this cheat if enabled are:

- **You will not be able to skip landing/take-off/refueling sequences.** Trying to skip them will pause the game instead.

- You will able to pause the game after getting shoot down letting you restart or quit the mission. You can also be able to pause the game as soon the mission starts.

- When paused, the right analog stick will still react to your inputs.

### Force maximum LoD for hangar planes

Will force the game to display the high-poly 3D models for all planes while in the hangar when the camera is not focused on them.

This can cause significant performance drops if the model of your SpW as well your wingman's aircraft and SpW are also present and the **GROUND REFLECTION EFFECT** value from the **HANGAR** script is also enabled.

----

![aczGCET_img01d](https://github.com/user-attachments/assets/f1fd686d-a48b-4b85-b0a2-b647585256c5)

----

### Force maximum LoD for NPC objects during a mission

Will force the game to display the highest level of detail for all entities in the current mission. This will prevent their 3D models from switching to their low-poly versions when the camera is far away from them (the "dorito" thing). The cheat will also increase the visibility range of of these entities allowing you see them from far away, especially when the **EXTENDED MODIFICATIONS** script is enabled.

### Force maximum terrain geometry/texture LoD

Will force the highest level of detail available for terrain geometry as well force the highest level of quality of the textures used for it. This will also apply to objects that are separate objects from the terrain and serve as decoration (such as buildings, bridges, etc).

### Misc VFX modifications

Will apply some modifications to the game's particle emitter system. These are:

- The position of fire trail that spawns behind your aircraft when you are shoot down.
- The removal of the distortion effect that appears when a MPBM missile detonates.
- The movement of the clouds in a stage will be completely stopped.

----

The trail of fire and debris that spawns after shooting a target down (including your plane) will have its point of origin moved so it gives the target the effect of going down engulfed in flames.

![aczGCET_img06b](https://github.com/user-attachments/assets/fc68983e-da4f-408a-9173-2919321f39a3)

----

### Disable screen blur effect

Disables the screen blur effect used in some stages and pre-rendered cutscenes. **Heavily recommended to enable if taking screenshots at very high resolutions!.**

If you are using older versions of PCSX2 (before the 2.0 update), you _really_ wanna enable this cheat, as they have inaccuracies emulating the blur effect.

----

Screenshots taken from PCSX2 1.7.0. This build has problems emulating the screen blur effect, so this cheat will remove it.

![aczGCET_img04](https://github.com/user-attachments/assets/dca04789-0498-4b93-870a-6a15f3fb3634)

----

### IFF and TGT box HUD modifier

Increases the visibility range of the target box for targets that are far from your current position, as well always display their IFF tag. Highly recommended to use it with the **Extended modifications** script, as the TGT box visibility range is tied to a stage's draw distance, which the script will modify to increase it.

In some missions there are targets grouped in clusters. This might can cause some visual cluttering, making it difficult to pick a target.

----

![aczGCET_img07c](https://github.com/user-attachments/assets/dba205d0-62d8-4e9d-b5ec-7d142e5ea60b)
![aczGCET_img07d](https://github.com/user-attachments/assets/cb76886a-c483-4ef1-8681-7c9106ca5426)

----

### Wingman engagement modifier

The engagement range of your wingmen will be increased letting them engage targets that are even further from your position. Best used with the **WINGMAN ATTACK MODIFIER** script enabled.
