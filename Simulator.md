# Simulator Tab
_New in Version 2.0_

## Motivation
There are protocols where it is not enough to fire a bunch of fuzzed packets against the device and hope to break them. More adavanced protocols have several states and use e.g. sequence numbers to refer to previous messages in a session. These data must be captured during interacting with the device and manipulated in a certain way e.g. increase a sequence number by one.

This is were the Simulator tab comes into play. Here you can configure label values to be learned during simulation time and even apply formulas to these values or get them from external programs. We will explore the features of the Simulator tab based on the challenge response procedure between a smart home central and a wireless remote control.

## Getting started
First we start as usual by capturing messages with a Software Defined Radio and label the data in Analysis tab (see below). Of course, you can edit the labels later in the Simulator tab but the protocols from Analysis are useful for bootstrapping.

[[images/simulator_analysis.png]]

Now, move to the Simulator Tab and drop your protocol from the tree view on the left to the flow graph on the right. You will see the logical flow of your messages as shown in the below image.

[[images/simulator_overview.png]]

## Configuration options
### Message direction (participants)
Next, we want to configure the flow graph to match our use case. Simply __right click__ on a message in the flow graph to edit it's __source__ and __destination__. You can choose any participant that you have defined in project settings. For convenience, you can also configure available participants in the __Participants__ tab located on the most right of the __Flow Graph__ tab.

### Rules
Use the __context menu__ of the flow graph to add __rules__ (``` if then else ```). This allows you to model protocol state machines and e.g. send responses only when certain conditions are met.

### Actions
Using the __context menu__ (right click) of the flow graph you can add actions to arbitrary positions allowing you to deal with more complex scenarios:

* __Goto__ enables to jump to arbitrary items in the flow graph. Simply choose the desired item from a dropdown menu. 
* __Counter__ actions increase their value by a (configurable) number each time they are hit during simulation. In combination with rules and Goto actions this enables stateful fuzzing.
* __Sleep__ will pause the simulation for a selected time.
* __Trigger Command__ enables you to call external programs so you can e.g. send an E-Mail as soon as simulation reaches a certain state.

### Label configuration
Using the table on the bottom of the Simulator tab you can define how the values of labels shall be determined. You have five options for this:
* __Constant value__ will match against the defined value of the label. If the value does not match during simulation the message will not be accepted. You can configure the value in the __Messages__ tab on the right of the __Flow Graph__ tab.
* __Live input__ will insert the value of the label during simulation time. This is especially useful if a value is not known beforehand e.g. a sequence number.
* __Formula__ allows you to calculate a value based on previous messages. You can write arbitrary python expressions here and refer to previous label values e.g. with ``` item1.sequence_number + 1```. This will insert the value of the first message's sequence number (which may be a live input) incremented by one. This way to can refer to previous values and manipulate them as desired. 
* __External program__ is useful when you have an external program (e.g. AES encryption) that produces the desired value for a label. When called during simulation, your external program will get all previously received and sent messages for the certain participant. The messages and their directions will be passed to STDIN of your program.
* __Random value__ will insert a random value from a customizable range.

## Starting the simulation
Once everything is configured, you can click the __Simulate...__ button on the bottom left of the Simulator tab. This will bring up the __simulation dialog__:

[[images/simulator_dialog.png]] 

Before starting the simulation, you should configure a SDR for receiving and transmitting in the __RX settings__ and __TX settings__ tab, respectively.

During simulation, the currently captured signal will be shown under __RX status__ so you can quickly debug RX issues. This capture is limited in size, if you want to capture everything simply check the __Capture complete RX__ checkbox,  but be aware that this will constantly use more and more RAM. With the save button on the right you can save the current capture to further investigate it in Interpretation.

To start the simulation use the __Start__ button at the bottom of the dialog. During simulation you will see a log what is currently happening and be informed e.g. about mismatching constant values like shown below:

[[images/simulator_log.png]] 

After simulation, you will find the transcript in the __Transcript__ tab located at the left of the Simulator tab. You can also save this transcript or open it directly in Analysis for further investigations.