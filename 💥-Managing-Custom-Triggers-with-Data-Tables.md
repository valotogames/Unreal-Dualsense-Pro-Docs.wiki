
So, you've been using the console commands from our **[[🎮-DualSense-Trigger-Effects:-Console-Commands-&-HEX-Reference]]** page and found some killer trigger effects. Awesome. But now what? You don't want to hard-code those HEX arrays in every single Blueprint, do you? That's a maintenance nightmare.

This tutorial shows you how to store all your custom HEX trigger effects in a central **Data Table**. This makes them reusable, easy to tweak, and simple to call from any Blueprint.

## Step 1: Create the Data Structure (Struct)

First, we need to create a Structure that will define what each row in our Data Table looks like.

1.  In the Content Browser, right-click and go to **Blueprints > Structure**.
2.  Name it something like `S_Trigger_Raw`.
3.  Open the new Structure.
4.  Add one variable:
    * **Variable Name:** `Raw_Trigger`
    * **Variable Type:** `String`
    * **Container:** Change from "Single" to **"Array"**.
5.  Save and close the Structure.


> **Why an Array of Strings?**
> The `Custom Trigger` node in Blueprints requires an **Array of Strings** for its `Hex Bytes` input. Each string in the array represents one byte (e.g., "0x22").

<img width="620" height="266" alt="S_Trigger" src="https://github.com/user-attachments/assets/c3b77894-27e2-4687-99e9-728d4fb8db1f" />


## Step 2: Create the Data Table

Now we'll create the Data Table that uses this structure to store our effects.

1.  In the Content Browser, right-click and go to **Miscellaneous > Data Table**.
2.  A "Pick Row Structure" window will pop up. Find and select the `S_Trigger_Raw` (or whatever you named it) structure you just created.
3.  Click **OK** and name your new Data Table something like `DT_TriggerEffects`.
4.  Open the Data Table. You can now add rows. Each **Row Name** is the unique ID you'll use to call the effect.
5.  For each row, expand the `Raw_Trigger` array and add **10 elements** (one for each byte).
6.  Fill in the string values for each byte based on the effects you found using the console.

Here is an example of a Data Table with two effects, `Feedback_Trigger_L` and `Bow_Trigger_R`.


**Example Row (Bow Effect):**
* **Row Name:** `Bow_Effect_R`
* **Raw_Trigger:**
    * `[0]` "0x22"
    * `[1]` "0xFE"
    * `[2]` "0x03"
    * `[3]` "0xF8"
    * `[4]` "0x00"
    * `[5]` "0xF5"
    * `[6]` "0x2A"
    * `[7]` "0x00"
    * `[8]` "0x00"
    * `[9]` "0x08"

<img width="644" height="351" alt="DS_BaseTable" src="https://github.com/user-attachments/assets/ac1f9311-62b4-409a-ac76-098b618fde34" />


## Step 3: Call the Effect in Blueprint

This is the easy part. Now, anywhere in your game (like your Player Controller or Character Blueprint), you can call these effects by their Row Name.

1.  Get a reference to your Data Table (you can make this a variable).
2.  Use the **Get Data Table Row** node.
3.  Use the **Break S_Trigger_Raw** node on the `Out Row` pin.
4.  Call the **Custom Trigger** node.
5.  Connect the `Raw Trigger` (String Array) pin to the `Hex Bytes` pin.

Here is the complete Blueprint logic:
<img width="818" height="308" alt="DataTableRef" src="https://github.com/user-attachments/assets/4e28be62-9177-4c42-9e86-6fd579d5c65e" />


That's it! Now to add a new effect or change an old one, you only have to edit the `DT_TriggerEffects` Data Table, and every Blueprint that references it will be updated automatically.

---
<p align="center">
  <a href="https://github.com/rafaelvaloto/Unreal-Dualsense-Pro-Docs/wiki">Back to the home</a>
</p>
