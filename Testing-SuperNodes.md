# Setup (Done by Test Engineer/Supervisor)

The setup should be done by the test station engineer or supervisor beforehand. If any part of the supernode test is not set up, the operator must consult the test station engineer or the supervisor.

The following will guide you through plugging successive nodes in for testing.

## Preview of Complete Setup
Here is a quick reference for what the setup should look like. This will be broken down into steps below.

<img width="883.5" height="665" alt="image" src="https://github.com/user-attachments/assets/48311d99-17ae-4301-9505-b9ee49e6ca8b" />

## Plugging in the Next Supernode

It is important to follow these steps in order, so they will be numbered accordingly.

### 1. Connect DC-In Output

The first step will involve setting up the connection between the DC In power supply and the Supernode. This demonstration will be using a modified Node90 jury rigged for this purpose. This should always be available to the operator, but in the event it is absent, consult the test engineer or supervisor for alternatives.

**CRITICAL: First, make sure that NEITHER the Supernode nor DC-in component are plugged in or powered on while doing this step! This is critical, as missing this step can put you at risk of electric shock!**

Connect the output of the DC-in component to the 'DC-IN' and ground ('GND') of the Supernode, as shown below. Black goes to 'GND' and Red goes to 'DC-IN.' Use a suitable thin, pointy object to push down the orange plates to secure the wires in the slots. This guide recommends a screwdriver or small needle-nose pliers. **Once again, both the DC-in and the Supernode MUST NOT be powered while this is being done!**

<img width="400" height="400" alt="dc_in_setup_no_poe" src="https://github.com/user-attachments/assets/42abaa9f-0151-4b1e-97ac-07735af5247c" /> 
<img width="400" height="400" alt="screwdriver_to_dc_in" src="https://github.com/user-attachments/assets/57d3c871-8167-4547-9636-40c08e3f158e" />

---

### 2. Connect Supernode Input and Output Channels

<img width="531.43" height="400" alt="image" src="https://github.com/user-attachments/assets/6c759820-01e8-4388-b332-5162e411a17c" />

Note the channels on the node, they should be oriented accordingly.

---

### 3. Connect PoE and Control Port

**Important Note: It is recommended to plug in PoE first, then plug in the Control Port cable.** This is because sometimes the Supernode has trouble initializing with this connected.

<img width="400" height="400" alt="poe_ctrl_snode" src="https://github.com/user-attachments/assets/26dfc72c-329b-4b5f-8b59-4a6354e4c3ab" />

---

### 4. Test Arguments 

Find the node's ID information on the right of 'INSPEXTOR' and above CH5-8. 
Note the serial number and Rev here, "R2" means Rev2:

<img width="400" height="400" alt="sn_mac_label_snode" src="https://github.com/user-attachments/assets/3824e867-3dbb-4343-b772-7ca2f9ed5cfe" />

So the test arguments for this particular Supernode are:

**SN:** *50190*

**Rev:** *Rev2*

**Device String Argument:** *super*

So the full test script line is this: 

```
python test.py 1 50190 rev2 super
```

If you don't know where to put this, [check out this page](https://github.com/Test-Station-Engineer/Testbench-Station/wiki/Testing-Node90-(CC,-CV,-CCUV,-USBC)#ensure-test-station-directory-is-open-vs-code). Press Enter to run the command and start the test.

---

### 5. Optional / Conditional Steps Before Testing

This is listed as "Optional / Conditional" because it is something you can do before testing, that is not normally required. But depending on the status of the device you are testing, these steps may need to be done. The working test operator will be notified if this is the case, either prior to testing, or if they encounter issues related to it, and troubleshooting by the test engineer calls for it. The test operator should consult the test engineer for further clarification on any of this if they are curious. 

**1. Unplug Control Port to Node / Test Board**

> <img width="300" height="400" alt="image" src="https://github.com/user-attachments/assets/9a313b0d-a2b8-431c-8f5b-ccdbe359a27c" />

**2. Power DC-In Module in Advance** — Assuming the modified DC-In node is being used, use the cable marked "Injector PoE" and plug it into the PoE port of this modified node. **WARNING: It is critical that [the "Connect DC-In Output" step is done first and correctly.](https://github.com/Test-Station-Engineer/Testbench-Station/wiki/Testing-SuperNodes#1-connect-dc-in-output). Leaving wire ends exposed from a powered device may result in an electric shock. The test operator is to consult the test engineer or supervisor if confused or in need of assistance with this.**

> <img width="400" height="400" alt="dc_in_poe" src="https://github.com/user-attachments/assets/071536b9-6f36-4eac-9575-28fd45ad0fde" />

---

### 6. DC-In Testing

When the DC-In Test is ready, the test operator should see a prompt that looks like this:

<img width="705" height="204" alt="dc-in_popup" src="https://github.com/user-attachments/assets/bee1984a-9143-4f36-b950-8eb4f0af6ddb" />

To set this step up, unplug PoE from the Supernode and make sure the DC-In component is powered and on. 

This guide will assume the DC-In modified node is being used, in which case powering it via a DC injector is required to deliver maximum DC power.

The order at which this is done shouldn't matter, unless later specified by the supervisor. 

<img width="400" height="320" alt="Injector_no_poe" src="https://github.com/user-attachments/assets/22295d60-5a1a-4fea-a00a-d3e76810356d" />


Next, locate this white cable, labeled 'Data Cable', and plug the other end into the Supernode PoE.

<img width="400" height="400" alt="data_cable" src="https://github.com/user-attachments/assets/52a2a4f7-39bc-40a5-bb7d-9ec880a33be8" />
<img width="400" height="400" alt="dc-in_setup_close_up" src="https://github.com/user-attachments/assets/98f293f2-1727-4e53-97b2-6dee345be741" />

This will give the Supernode an IP address, while the DC-In component is the new power source for the node.

Below is the complete setup. Notice the normal PoE cable is unplugged and unused here:

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/05c4bec9-a2e2-48ab-8d81-8033890a976f" />

---

### 7. Removing DC-In

**Before removing the DC-In Outputs from the Supernode, make sure both power to DC-In and the Supernode has been unplugged first!** The outputs can be removed the same way they were installed - with a screwdriver or some other thin, sturdy instrument pressing on the 2 orange plates on either end holding the outputs down.

<img width="400" height="400" alt="screwdriver_to_dc_in" src="https://github.com/user-attachments/assets/57d3c871-8167-4547-9636-40c08e3f158e" />

You can then remove everything else connected to the Supernode in any order. Remember for testing the next Supernode to not plug power back in to the DC-In component until the outputs of it have already been connected to that Supernode.