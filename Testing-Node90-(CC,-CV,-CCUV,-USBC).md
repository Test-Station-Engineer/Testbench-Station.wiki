# Setup

## Load Machine
Before we set up the load channels, we should ensure that the load machine is ready to go.
First, make sure the load machine screen is on and displaying. If it is off, meaning the screen isn't glowing orange with text, press the 'POWER' button on the bottom left:
<img width="850" height="640" alt="image" src="https://github.com/user-attachments/assets/cf09dfcd-6f9e-4cc3-8172-046a968f2baa" />

If the 'POWER' button does nothing, call for support. All of the equipment should already be set up before the operator begins testing.

Next, ensure the load input is set to 'OFF' if it is on. In the image above, we can see the load is set to 'OFF.' If it says 'ON', then press the 'Input on/off' button to toggle it 'OFF.' 

## PoE Port
Plug in the gray PoE cable into the node's 'PoE' port, as shown:
<img width="850" height="563" alt="poe" src="https://github.com/user-attachments/assets/b6946abb-afbb-4f35-93b6-a611e6333345" />

## Setting Up the Input Port aka Control Port
To set up the input port aspect of the test station, follow the visual shown below:
<img width="850" height="496" alt="Input_Port_Splitter_1" src="https://github.com/user-attachments/assets/270a3eba-fc00-4401-9f11-e215571cd2b0" />

## Load Channels
Ensure the load channels are connected to the node as shown from the yellow cables below:
<img width="850" height="640" alt="image" src="https://github.com/user-attachments/assets/eac66612-c7cf-4b93-9015-5982addfce2d" />

It is recommended, but not required, that the operator matches the channel number (CH-#) label on the node to the output_# on the test circuit, as shown here.

<img width="850" height="736" alt="output1_and_output2" src="https://github.com/user-attachments/assets/0b84be8f-6b4b-4005-9d82-067d6e0a2084" />

Note: See the black splitter on one of the 2 output channels? That is used for testing the channel's ability to send data to the input port. Besides the load, that should be the only cable connected to this splitter.

The complete setup should look like this:

<img width="850" height="640" alt="image" src="https://github.com/user-attachments/assets/54cae353-1699-4b8b-9424-a7856c60a044" />

## Ensure Test Station Directory is Open (VS-Code)

Look at the bottom of the screen, at the taskbar. Look for this symbol (VSCode app) and click on it.

<img width="719" height="62" alt="taskbar_vs_code" src="https://github.com/user-attachments/assets/b05c8cb4-bfd2-4431-a7fd-ca9962a995ca" />

If it isn't there, press the Windows key on the keyboard and type "Operator." There should be an application shortcut called "Test Station Operator" appear. Click on it.

<img width="850" height="478" alt="open_test_station_operator" src="https://github.com/user-attachments/assets/7e534286-7236-4880-a2cd-83b7ffd2ec21" />

There should now be a terminal that looks something like this:

<img width="812" height="148" alt="image" src="https://github.com/user-attachments/assets/c2216ab3-67b0-44ca-a301-00ed05c9154f" />

This is where the operator will start and view the test process from. The size of the terminal may vary, but the layout can be expanded if it is too small.

Once this is open and the physical test station is set up, the operator is ready to begin testing. All that is needed now is to know the parameters for the device that needs to be tested. 

# Finding Test Arguments

When testing a Node90, the operator needs to confirm what kind of Node90 they are working with. The best way to determine that is to look under the node for the Inspextor Product label, as shown below.

## CC Node
<img width="850" height="457" alt="node90_back" src="https://github.com/user-attachments/assets/91338298-7956-495c-a92c-ce592eec992c" />

Looking on its underside, we can see that this is a "CC" node from the "CC0-10" which means we will need to run a CC Node Test. 

Next we need to know the serial number and Rev number of this device: 

<img width="850" height="470" alt="node90" src="https://github.com/user-attachments/assets/2216a84d-664b-4dc0-a57c-bafbe5d625e0" />

So this example will be using:

Serial Number: 35423
Rev: Rev8
Node Type: CC

In the terminal for the test station directory, type the following:

```
python test.py 1 35423 rev8 cc
```

Note: The "1" here just means the test_id. This value is a temporary holdover from a previous version and it never needs to be changed.

Here are the visual indicators for other Node90 devices:

## CV Node
Either of these are visual indicators of a CV node:

<img width="850" height="393" alt="node90_cv" src="https://github.com/user-attachments/assets/8d7d50aa-bedc-4fb9-b01d-0ee814bff086" />
<img width="850" height="385.3" alt="node90_cv_back" src="https://github.com/user-attachments/assets/b3f2350b-acb0-4280-8fd6-351000935ca4" />

```
python test.py 1 35423 rev8 cv
```

Note: Remember to update this to reflect the Rev and Serial Number that is being used, as shown in the CC Node Example above this one.

## CCUV Node

<img width="850" height="350" alt="node90_ccuv_back" src="https://github.com/user-attachments/assets/fea4e0e5-2539-47a3-a800-63ead38cf78a" />

```
python test.py 1 40458 rev10 ccuv
```

Note: Remember to update this to reflect the Rev and Serial Number that is being used. In the above case a rev10 with SN 40458 is being used.

When you have typed out the full test command from the above steps, press 'Enter' to start the test.

# Testing

Now we will focus on what you should see in the terminal during the testing process. 

When you have typed out the full test command from the above steps, remember to press 'Enter' to start the test.

Attached below is a video of what should be happening. Note that this is a CC Node test, and that other types of nodes will look slightly different.

Remember that if at any point an operator is confused or encounters difficulties, they should consult with the test station support specialist or their supervisor for assistance.

https://github.com/user-attachments/assets/edb1d1b3-5c90-4b6c-bf73-4eb3136aefac


