## Free movement mode

### Activation

While on a mission click on the **Free movement mode** script. Your aircraft will stop in its current position and you will be able to move it around. While in this state, you'll also gain partial invincibility.

|**BUTTON**|**ACTION**
|-|---------------
TRIANGLE | Move up 
CROSS | Move down 
CIRCLE | Move right 
SQUARE | Move left 
R1 | Move forwards 
L1 | Move backwards 
L2 | Yaw left 
R2 | Yaw right 
L-STICK UP | Pitch up 
L-STICK DOWN | Pitch down 
L-STICK LEFT | Roll left 
L-STICK RIGHT | Roll right 
D-PAD LEFT | Rotate 45° left 
D-PAD RIGHT | Rotate 45° right 
D-PAD UP | Set rotation to 0° 
D-PAD DOWN | Set rotation to -45° 

### Notes

- While on this mode, the HUD will stop updating and will display the last values before the script was activated and until deactivation. The radar however will keep track of the objects around the spot where you activated the script. The radar used in the pause screen will not be affected by this script either.

- Some special attacks (such as the ADFX-02's MPBM or Excalibur's laser) can still damage/shoot you down. If you have special codes that give your aircraft full immunity, use them!

- You can still run out of time or fail the mission due to exiting the engagement area.

- The free movement mode seems to be a remnant of a debug/developer toolset. Movement actions already mapped to the DualShock 2's buttons gives this speculation more credence.

****

## Edit player/wingman weapon parameters

### Activation

While on a mission or flying in **FREE FLIGHT** mode click on the **Edit player/wingman weapon parameters** script. On successful activation the **[MISC] WEAPON AND ATTACK SETTINGS** entry will created under the separator record and you'll be asked to restart the mission for every change made. If the wingman is present a separate entry for them will be also created.

```
+ [MISC] WEAPON AND ATTACK SETTINGS
┃
┗ - + Player (same entries will created for Pixy/PJ if also present)
    ┃
    ┣ - + Ammo parameters
    ┃   ┃
    ┃   ┣ GUN starting amount
    ┃   ┣ Standard missile starting amount
    ┃   ┣ SpW 1 starting amount
    ┃   ┣ SpW 2 starting amount
    ┃   ┗ SpW 3 starting amount
    ┃
    ┣ - + SpW loadout
    ┃   ┃
    ┃   ┣ SpW slot 1
    ┃   ┣ SpW slot 2
    ┃   ┗ SpW slot 3
    ┃
    ┣ - + GUN parameters
    ┃   ┃
    ┃   ┣ Pipper range visibility
    ┃   ┣ Bullet travel distance
    ┃   ┣ Attack interval (affects wingman only)
    ┃   ┣ Fire rate
    ┃   ┣ Attack duration (affects wingman only)
    ┃   ┣ Fire dispersion
    ┃   ┗ Damage
    ┃
    ┗ - + Missile parameters
        ┃
        ┣ Lock-on range
        ┣ Missile travel distance
        ┣ Launch delay (affects wingman only)
        ┣ Launch rate 1 (affects wingman only)
        ┣ Launch rate 2
        ┣ Accuracy
        ┗ Damage
```

### Ammo Parameters

#### GUN starting amount
The amount of gun rounds you (and your wingman) start the mission with.

#### Standard missile starting amount
The amount of missiles you (and your wingman) start the mission with.

#### SpW 1/2/3 starting amount
The amount of SpW ammo you (and your wingman) start the mission with.

### SpW loadout

#### SpW slot 1/2/3
Displays the numeric IDs of the SpW assigned to the Player's (and the wingman's) aircraft.

### GUN parameters

#### Pipper range visibility
At which distance should the gun's pipper become visible when targeting an enemy.

#### Bullet travel distance
How far will bullets fly.

#### Attack interval (affects wingman only)
If the wingman is after an enemy, he should fire at it every N seconds.

#### Fire rate
Amount of bullets released per fire.

#### Attack duration (affects wingman only)
For how long will the wingman fire towards an enemy.

#### Fire dispersion
Controls the GUN's dispersion when firing.

#### Damage per bullet

How much damage will every single round fired do.

### Missile parameters

#### Lock-on range
Displays the distance range required to get a lock-on on a target.

#### Missile travel distance
How far the missile will fly when launched.

#### Launch delay (affects wingman only)
This parameter will set the wait in seconds between locking on the enemy and launching the missile.

#### Launch rate 1 (affects wingman only)
Unknown. Seems to be related to the wignman's launch rate.

#### Launch rate 2
How many seconds will the cooldown last after launching a missile.

#### Accuracy
Affects the tracking capabilities of a standard missile.

#### Damage
How much damage will a single missile do.

### How to use

- **Setting attack parameters**

  - For GUN settings:

    - Increase the **Pipper HUD visibility** and the **Bullet travel distance** and make sure both settings share the same value. The higher the value the farther the bullets will travel. See the **NOTES** section abut a potential firing lock that might happen.
  
    - Set the GUN fire rate to (or slightly close to) 0 to fire multiple rounds in a single button press. See the **NOTES** section abut a potential firing lock that might happen.
  
    - Set **Fire dispersion** to 0 to make the GUN fire in a "straight line".
  
    - Set **Damage per bullet** to 255 to insta-kill any target.

  - For MISSILE settings:

    - Increase both **Lock-on range** and **Missile travel distance** and make sure both settings share the same value. See the **NOTES** section abut a potential firing lock that might happen.
  
    - Set **Launch rate 2** value to 0 for insta-launch. See the **NOTES** section abut a potential firing lock that might happen.
  
    - Set **Accuracy** to 255 or higher so the missiles launched will always hit on the target. Ironically, very high values can make the missile miss the target.

    - Set **Damage** to 255 to insta-kill any target.

- **Ammo parameters**

You can change the amount of ammo you start with for each mission restart. These ammo parameters have limits:

  - GUN ammo : up to 65535

  - Standard missile ammo: up to 255

  - SpW 1/2/3 ammo: up to 255

Your wingman will have infinite GUN and standard missile ammo, however he can still run out of SpWs.

- **Use any Special Weapon regardless of aircraft**

By changing the values in the **SpW slot 1/2/3** entries you can change your (or the wingman's) aircraft's SpW. Before changing, make sure you are editing the right slot. This can be checked by the SpW you select during the aircraft selection screen or while refueling.

For example, if you chose to fly with the F-15C, the default SpW slots would be assigned this way:

  - Slot 1: XMAA
  
  - Slot 2: UGBL
  
  - Slot 3: QAAM

If you choose the QAAMs as your SpW then you will need to edit the value in the **SpW slot 3** entry to change weapons. The same needs to be done if you change your SpW while refueling. If you switch to XMAAs from QAAMs then you'll need to edit the value in the **SpW slot 1** entry instead.

- **SpW ID list:**

|**ID**|**Special Weapon**
|--|---------------
| 1|UGB
| 2|UGBL
| 3|GPB
| 4|SFFS
| 5|FAEB
| 6|BDSP
| 7|NPB
| 8|RCL
| 9|SOD
|10|LASM
|11|LAGM
|12|XAGM
|13|XLAA
|14|XMAA
|15|SAAM
|16|QAAM
|17|ECMP
|18|NTRL [1]
|19|RCAM [1]
|20|TLS [1]
|21|MPBM [1]
|22|TLS (ADFX-01) [1]

Once you have done your changes, restart the mission so they can take effect.

### Notes

- [1] **The wingman won't use any of these SpWs if set to.** He'll just launch standard missiles instead. The reason for this is still unknown.

- If there are way many rounds fired or missiles launched the game will prevent the Player (or NPCs) from firing until the released rounds/missiles are unloaded from the game's memory. This might be some sort of measure to prevent a memory overflow which might lead to a game crash.

- If you are trying to do some funny stuff like making the A-10 fire four TLS at the same time because it has four hardpoints for its SpWs then unfortunately you won't be able to so due to the way the SpWs and the action of firing them are programmed.

- The Neutralizing Agent (NTRL) and the Reconnaissance Camera (RCAM) are leftovers from Ace Combat 5: The Unsung War, as Ace Combat Zero was built on (or uses a variant of) the engine used in AC5.

  The NTRL will behave like a UGB when dropped on targets but the smoke/gas/mist effect that it should create like when used in AC5 is missing due to its particle emitter data not being ported to this game.
  
  The RCAM will have its HUD graphics on screen and play the shutter SFX when "fired", but nothing else will happen.

- When switching SpWs the aircraft will still use its default SpW's 3D models. If you entered the mission carrying UGBLs and decide to switch to QAAMs then a QAAM will use the UGBL's 3D model when launched.

## Aircraft/SpW/COLOR randomizer

### Activation

Click on the **Aircraft/SpW/COLOR randomizer** script to activate it, at any point in the game. The randomization process will take place before a mission starts.

### Notes

As long the script is active it will assign you a different aircraft, livery and SpW every time you enter a mission, be it a campaign or FREE FLIGHT one. The script will also prevent assigning the same aircraft twice in a row, so you'll get one unique aircraft until you have flown with all 36 ones available in the game (this will also include aircraft that you haven't unlocked yet).

## NPC attack behavior modifier

Both allied and enemy NPCs will have their attack stats increased so they can attack more often (if they are programmed to attack in the first place, as some NPCs are not).

### Activation

At any point in the game click on the **NPC attack behavior modifier** script. While active it will check if you are in a mission and if you are, it will apply the modifications.

****

## Wingman attack behavior modifier

Your wingmen will have their attack stats increased so they can fire more often. Coupled with the **[ACZGCT] WINGMAN: engagement range mod** cheat they will be able to target enemies that are further away from your current position.

### Activation

At any point in the game click on the **Wingman attack behavior modifier** script. While active it will check if you are in a mission and if you are, it will apply the modifications.

****

## Select mission

Lets you play/enter any stage/mission.

### Activation

Click on the **Select mission** script. It can be activated at any point in the game but it will only take effect once you enter a mission. When activated, a memory record will be created and attached to the script named **Type the mission's ID**. Click on the non-alphanumeric value to change it to the value of your choice then enter the mission in the mode of your choice.

Here's the stage/mission list and their IDs:

|ID|MISSION
|-|-|
|0 or 78| Glacial Skies
|1 or 79| Annex
|2 or 80| The Round Table (M)
|3 or 81| The Round Table (S)
|4 or 82| The Round Table (K)
|5 or 83| Juggernaut (S)
|6 or 84| Juggernaut (M)
|7 or 85| Juggernaut (K)
|8 or 86| Flicker of Hope
|9 or 87| Diapason
|10 or 88| Bastion
|11 or 89| Merlon (M)
|12 or 90| Merlon (S)
|13 or 91| Merlon (K)
|14 or 92| Sword of Annihilation
|15 or 93| Mayhem (M)
|16 or 94| Mayhem (S)
|17 or 95| Mayhem (K)
|18 or 96| The Inferno
|19 or 97| The Stage of the Apocalypse
|20 or 98| Lying in Deceit
|21 or 99| The Final Overture (M)
|22 or 100| The Final Overture (S)
|23 or 101| The Final Overture (K)
|24 or 102| The Talon of Ruin
|25 or 103| The Demon of the Round Table (M)
|26 or 104| The Demon of the Round Table (S)
|27 or 105| The Demon of the Round Table (K)
|28 or 106| The Valley of Kings
|29 or 107| ZERO
|30 or 108| The Gauntlet
|46| VS stage 1
|47| VS stage 2
|48| VS stage 3
|49| VS stage 4
|50| VS stage 5
|51| VS stage 6
|53| VS stage 7

### Notes

- (M) stands for MERCENARY, (S) for SOLDIER and (K) for KNIGHT.

- **VS stages can't be entered in FREE FLIGHT mode.**

- The mode in which you'll enter mission depends on the ID you type. Setting the value to 0 will make you enter the Glacial Skies mission as if you are playing in FREE MISSION mode while setting it to 78 will enter it in FREE FLIGHT mode.

## Transparent image render creation

These scripts will modify a scene's graphic parameters and get the necessary images to create transparent image renders.

### Activation

While the **Gameplay** script is active, click on any of the scripts under the **[IMAGE RENDER CREATION]** to activate the desired function.

#### Isolate 3D objects

Will remove the background and any particle effect in the scene, leaving only your aircraft, NPCs and interactable objects against a pitch black color background.

#### Generate alpha mask

Does the same as the as previous script but makes your aircraft, NPCs and interactable objects white against a pitch black color background.

#### Isolate VFX

Again, does the same as the previous scripts but only leaves the particles effects that have spawned in the current scene.

#### Notes

- The **Generate alpha mask** and **Isolate VFX** will not work while using the COCKPIT camera view.

- You can only have script active at the time.

- Deactivating the **Gameplay** script will also disable any of these if also active.

### Examples

- Original image.
![aczgct_misc_imgrc_01](https://github.com/user-attachments/assets/7c35e1ba-3494-4681-b255-0c47e780456d)

- **Isolate 3D objects** script active.
![aczgct_misc_imgrc_02](https://github.com/user-attachments/assets/e669e82d-97fe-4fab-8a0a-ddddd019e9b6)

- **Generate alpha mask** script active.
![aczgct_misc_imgrc_03](https://github.com/user-attachments/assets/2ff2f68d-35ae-4b75-800c-d1f9eafe7511)

- **Isolate VFX** script active.
![aczgct_misc_imgrc_04](https://github.com/user-attachments/assets/8d0f8134-d5b2-44a3-b859-72b3689d1f29)

