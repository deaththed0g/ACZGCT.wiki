# [ENVIRONMENT]

## Minimal modifications

If you don't want to modify the environment settings of a stage beyond some basic settings you can enable the following cheats from the PNACH file provided:

- [ACZGCT] Force maximum LoD for NPC objects during a mission

- [ACZGCT] Force maximum terrain geometry/texture LoD

- [ACZGCT] Disable blur effects

This is ideal if you want to take screenshots at very high resolutions without many graphic changes.

****

## Extended modifications

### Activation

Click on the **Extended modifications** script to enable it. The script can be activated at any moment in the game but it's preferable it is activate _before_ starting a mission, due to some environment parameters that need to be modified before the game loads and renders a stage.

When activated, the script will apply the following modifications to the current stage to change its look. The following modifications will be made:

- Draw distance

- Stage lightning

- Amount of clouds

- Foliage rendering distance

- If using deprecated versions of PCSX2, some environment effects will be disabled due to emulation issues.

### Issues

- Expect FPS drops while the script is active. The game's engine was not designed to have these graphics parameters cranked up.

---

### Examples

- Left images are the stages using the original default environmental settings, right ones are using the extended modifications script.

![aczGCET_img05a](https://github.com/user-attachments/assets/6e88c7d6-eefc-4c97-aaa7-23f1605e6eb2)
![aczGCET_img05b](https://github.com/user-attachments/assets/6986268b-40cb-4f9f-ad69-aa3c618aa231)
![aczGCET_img05c](https://github.com/user-attachments/assets/ebcc1099-2744-4926-b047-dff55ac0fd61)
![aczGCET_img05d](https://github.com/user-attachments/assets/8a3ecc20-d5c0-4c81-837c-8476a7f31cd4)

---

****

## Particle emitter modifier

### Activation

The script can be activated at any point in the game by clicking on the **Particle emitter modifier** script. The changes will be applied once you are in a mission.

When activated, the following emitters will be modified to increase the amount of particles spawned and/or change their behavior:

  - Missile smoke trails
  
  - Explosions
  
  - Aircraft firetrails after getting shoot down
  
  - Wingtip vortices:
  
    - Affects Player/wingman's aircraft.
	
	- Affects NPC aircraft during cutscenes only.

### Issues

-Be careful when activating this script. The game was not designed to have too many particles spawning at the same time so having many smoke trails and explosions effects rendered can noticeably drop the game's framerate and **even cause emulation crashes**. The chances of slowdowns and game crashes will greatly increase if the **Extended modifications** script is also active.

 Some case where game crashes are highly likely to happen:

  - Shooting multiple air targets down with multi-lock SpWs.
  
  - Shooting bombers down will spawn multiple fire trail particles from their airframes. Due to the amount of bombers to shoot down in missions such as **GLACIAL SKIES** and **THE STAGE OF THE APOCALYPSE**, it's just recommended to NOT to activate this script during these missions.

- If there are many missiles launched at the same time, the smoke trail particles can glitch out and generate zig-zag patterns. This can be noticeable if the **NPC attack behavior modifier** and **Wingman attack modifier** scripts are also active, which causes NPCs to fire more often.