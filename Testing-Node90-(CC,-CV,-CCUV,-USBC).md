# Setup

## Input Port aka Control Port

<img width="560.33" height="327" alt="Input_Port_Splitter_1" src="https://github.com/user-attachments/assets/270a3eba-fc00-4401-9f11-e215571cd2b0" />

# Finding Test Arguments

When testing a Node90, the operator needs to confirm what kind of Node90 they are working with. The best way to determine that is to look under the node for the Inspextor Product label, as shown below.

## CC Node

<img width="560.33" height="327" alt="node90_back" src="https://github.com/user-attachments/assets/91338298-7956-495c-a92c-ce592eec992c" />

Here we can see that this is a "CC" node from the "CC0-10" which means we will need to run a CC Node Test. 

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
