## 1. Defining the Weapon Actor Classes
First, we define our base Actor classes for the weapons. For this tutorial, we will set up `BP_AK47` and `BP_MP5`.

```cpp
/Game/Demo/Blueprints/Weapons/BP_AK47.BP_AK47
/Game/Demo/Blueprints/Weapons/BP_MP5.BP_MP5
```

<img width="252" height="117" alt="image" src="https://github.com/user-attachments/assets/e567cc40-c015-40c3-a9e5-6882260f72b2" />



## 2. The Custom Trigger Node
To ensure maximum customization for the triggers, we use the **Custom Trigger** node. This node allows us to configure the triggers using hexadecimal commands. 

According to the trigger examples documentation, command `0x26` is highly recommended for automatic guns.

<img width="292" height="125" alt="CUstomTrigger" src="https://github.com/user-attachments/assets/b8411e37-bfca-489e-828a-4224bb22a74a" />

As an alternative to CustomTrigger, we can use Automatic Gun.

<img width="710" height="215" alt="AlternativeTrigger node" src="https://github.com/user-attachments/assets/0f8aa55f-ea94-46cb-911a-6697e37b85b9" />



## 3. Weapon Variables and Storage
Inside the weapon class, create a variable named `Weapon Trigger`. Set its type to a String Array with 10 positions (index 0 to 9). This will store the hexadecimal configuration.

<img width="583" height="161" alt="Trigger_String" src="https://github.com/user-attachments/assets/0a55ec2b-9270-4275-910f-d3ff1d3f0a90" />

## 4. Real-time Prototyping
We can test the triggers in real-time through the console. The last byte in the string represents the frequency. We will pass the exact amount of shots per second: 10 for the AK47 and 14 for the MP5.

Run the following commands in the console to prototype:
*   **AK47:** `ds.SetTrigR 0 26 00 3 00 00 3a 3f 0 0 0a`
*   **MP5:** `ds.SetTrigR 0 26 00 3 00 00 3a 3f 0 0 0d`

## 5. Equipping the Weapon
Once the values are prototyped, store them in the `Weapon Trigger` string array for the respective weapon. 

When the weapon is equipped, the blueprint sends this trigger data to the controller. This modular approach means each weapon stores its own specific adaptive trigger configuration.

## 6. Updating the Controller Output
Add the **Update Output** node immediately after the Custom Trigger node. Select the `Hand Right` option to apply the effect to the right trigger.

<img width="954" height="179" alt="Complete_Code" src="https://github.com/user-attachments/assets/52e39ebd-441d-46a4-a290-bb17aa889fc6" />


## 7. Configuring the Firing Deadzone
In your `Fire` action logic, configure a deadzone of `0.85`. This ensures that the in-game shooting action only triggers after the physical resistance of the adaptive trigger has been overcome.

---
### Download
[Download the Example Project here](https://drive.google.com/file/d/1Xt84QNR5KxDa8F9S9Njv0oyM2RDFFO2v/view?usp=sharing)


## ⭐ Credits

* **A.D | Fab**
    * (A.D | Fab)[https://www.fab.com/sellers/A.D]
* **3D Models:**
    * ["AK-47(Disassembly of weapons)"](https://skfb.ly/6rzPT) by skartemka (Licensed under [Creative Commons Attribution](http://creativecommons.org/licenses/by/4.0/)).
    * "H&K MP5" by wisdom3D (Licensed under Creative Commons Attribution-NonCommercial).
* **Sound Effects:**
    * ["Rifle_Empty: AR15 Ejecting an Empty Magazine 1"](https://freesound.org/s/678868/) by DrinkingWindGames (License: Attribution 4.0).
    * "ak_fire3" by [jigokukarano_sisya](https://pixabay.com/users/jigokukarano_sisya-39731529/) from Pixabay.
    * "fire 4-9" by [Dennis](https://pixabay.com/users/dennish18-26151496/) from Pixabay.
    * Reload and Fire Sound Effects by bunny_cube98 and jigokukarano_sisya from Pixabay.
"""