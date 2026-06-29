# Setup

## Setting Up the Input Port aka Control Port
To set up the input port aspect of the test station, follow the visual shown below:
<img width="850" height="496" alt="Input_Port_Splitter_1" src="https://github.com/user-attachments/assets/270a3eba-fc00-4401-9f11-e215571cd2b0" />

## Load Machine
Before we set up the load channels, we should ensure that the load machine is ready to go.
First, make sure the load machine screen is on and displaying. If it is off, meaning the screen isn't glowing orange with text, press the 'POWER' button on the bottom left:
<img width="850" height="640" alt="image" src="https://github.com/user-attachments/assets/cf09dfcd-6f9e-4cc3-8172-046a968f2baa" />

Next, ensure the load input is set to 'OFF' if it is on. In the image above, we can see the load is set to 'OFF.' If it is 'ON', then press the 'Input on/off' button to toggle it 'OFF.' 


## Load Channels
Ensure the load channels are connected to the node as follows:
<img width="850" height="640" alt="image" src="https://github.com/user-attachments/assets/eac66612-c7cf-4b93-9015-5982addfce2d" />

Note 1: It is recommended, but not required, that you match the channel number (CH-#) label on the node to the output_# on the test circuit, as shown above.
Note 2: See the black splitter on one of the 2 output channels? That is used for testing the channel's ability to send data to the input port. Besides the load, that should be the only cable connected to this splitter.

The complete setup should look like this:

<img width="850" height="640" alt="image" src="https://github.com/user-attachments/assets/b31b370f-53a7-493f-a90b-b2d2eb983fea" />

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
With a CV Node, either of these are valid hints that you are working with a CV node:
<img width="850" height="393" alt="node90_cv" src="https://github.com/user-attachments/assets/8d7d50aa-bedc-4fb9-b01d-0ee814bff086" />
<img width="850" height="385.3" alt="node90_cv_back" src="https://github.com/user-attachments/assets/b3f2350b-acb0-4280-8fd6-351000935ca4" />

```
python test.py 1 35423 rev8 cv
```

Note: Remember to update this to reflect the Rev and Serial Number that you are using, as shown in the CC Node Example above this one.

## CCUV Node

<img width="850" height="350" alt="node90_ccuv_back" src="https://github.com/user-attachments/assets/fea4e0e5-2539-47a3-a800-63ead38cf78a" />

```
python test.py 1 40458 rev10 ccuv
```

Note: Remember to update this to reflect the Rev and Serial Number that you are using, in this case I am using a rev10 with SN 40458.
