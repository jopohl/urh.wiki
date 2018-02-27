# Simulator Tab
_New in Version 2.0_

## Motivation
There are protocols where it is not enough to fire a bunch of fuzzed packets against the device and hope to break them. More adavanced protocols have several states and use e.g. sequence numbers to refer to previous messages in a session. These data must be captured during interacting with the device and manipulated in a certain way e.g. increase a sequence number by one.

This is were the Simulator tab comes into play. Here you can configure label values to be learned during simulation time and even apply formulas to these values or get them from external programs. We will explore the features of the Simulator tab based on the challenge response procedure between a smart home central and a wireless remote control.

## Getting started
First we start as usual by capturing messages with a Software Defined Radio and label the data in Analysis tab (see below).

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
