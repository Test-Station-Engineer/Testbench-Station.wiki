# Setup

## Preparing the Node (MUST BE DONE FIRST)

This test procedure setup, like that of Supernodes, should also be set up in advance by the test station engineer. But in the event that it isn't, the operator may still choose to do so themselves, or contact the supervisor.

The first thing you will need to test a battery backup is a Node with CV 10 compatibility. 
A CV Node or CCUV Node will work. This example will be done using a CCUV Node. 

The Node MUST be set to CV 10 or CV 255 mode before being plugged into the battery. 
Otherwise, damage to the battery backup may result.

Again, if the operator is unsure of how to do any of this, they should contact the test station engineer or their supervisor.

## Preview of Completed Setup
Here is a quick reference for what the setup should look like. This will be broken down into steps below.

<img width="866" height="729" alt="BatteryBackup_Setup_Full" src="https://github.com/user-attachments/assets/43408aa9-03da-4efb-a707-4de0b5504d10" />

## Plugging in the Next Battery Backup

### 1. Connect Load Machine "Sense" Into Output 1

<img width="450" height="561" alt="Load_Mach_Sense" src="https://github.com/user-attachments/assets/9e90d7a4-ee8c-441a-8bcd-5ea8b487c84f" />

---
### 2. Ensure Node90 PoE and Control Port are connected

In the below image, the grey cable is PoE and the purple cable goes to the control port splitter and test station board.

<img width="450" height="450" alt="BatteryBackup_Node_PoE+Ctrl" src="https://github.com/user-attachments/assets/111cf99f-3996-4f68-9072-b51dcdd27ac7" />

---
### 3. Connect Node Output to Battery

Channel 1 or 2 of the node can be used. Make sure you are plugging in to the correct side of the battery. The correct side will have the following:
- Only 1 RJ45 Output, NOT 2.
- The Test Switch button, as well as "Test Switch" inscribed on the top cover on the same side. 
- "POWER IN" inscribed on top cover on the same side (in the below case, it uses an older cover with some wear - Image should be replaced in the future).
<img width="450" height="562" alt="BatteryBackup_to_Node" src="https://github.com/user-attachments/assets/7bf754c8-3755-44f9-9264-c64c18e26c72" />

---
### 4. Connect Battery Enable Switch (Pink Connectors)
This step can be done in any order with the others.

<img width="450" height="450" alt="Battery_Enable_Switch" src="https://github.com/user-attachments/assets/9e666865-bb7b-4f0a-ac8a-de9279f20c78" />

---
### 5. Connect Battery "POWER OUT" to Output 1
This step can be done in any order with the others.

Use the correct side and port, as shown below. The bottom port is what should be connected to the output. To identify the right side, look for the following features:
- 2 RJ45 outputs, NOT 1 (Use the bottom port)
- The pink battery connectors, as well as "BATTERY ENABLE SWITCH" inscribed on the top cover on the same side. 
- "CONTROLS PORT / POWER OUT" inscribed on top cover on the same side

<img width="450" height="523" alt="BatteryBackup_Output" src="https://github.com/user-attachments/assets/bf9c7ca6-c6c9-43c2-9afc-757a3ef38a3f" />

## Running the Test

This section will contain information about how to run the test and what to look for. This procedure contains some unique quirks that differentiate it from simpler devices like Node90.

### 1. Ensure Device is Labelled

For this step, the test operator will either be given batteries to test that already feature serial number labels, or will be told to assign the serial numbers. 

**Unlabeled (Left) and Labelled (Right) Batteries Example:**

<img width="400" height="800" alt="BatteryBackup_Alone_Unlabeled" src="https://github.com/user-attachments/assets/77fdcd45-00f8-4f24-bd09-d1fe44b63faa" />
<img width="400" height="800" alt="BatteryBackup_Alone" src="https://github.com/user-attachments/assets/f6dda588-ea2d-41f7-ad22-62b21f628d81" />


**If there is a label:** It is good to go. Move to the next step.

**If there is no label:** This is not a big deal, as unlike other devices they might see or test, these devices contain no internal serial number. This means the operator does not need to do anything technical, and only has to place SN labels on the device, as shown below.

**Make sure the label isn't blocking any part of the inscribed diagram.**

#### Label Placement:
<img width="394" height="340" alt="BatteryBackup_Alone_3" src="https://github.com/user-attachments/assets/dff6e270-4445-4aae-972f-badaded25177" />

---
### 2. Test Arguments

So the test arguments for this particular Battery Backup are:

**Node SN:** *40796*

**Battery Backup SN:** *00186*

**Rev:** *Rev2.2*

**Device String Argument:** *BB[Insert Battery Backup SN here]*

So the full test script line is this: 

```
python test.py 1 40796 rev2.2 BB00186
```

If you don't know where to put this, [check out this page](https://github.com/Test-Station-Engineer/Testbench-Station/wiki/Testing-Node90-(CC,-CV,-CCUV,-USBC)#ensure-test-station-directory-is-open-vs-code). Press Enter to run the command and start the test.

---
