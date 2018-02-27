# Simulator Tab
_New in Version 2.0_

## Motivation
There are protocols where it is not enough to fire a bunch of fuzzed packets against the device and hope to break them. More adavanced protocols have several states and use e.g. sequence numbers to refer to previous messages in a session. These data must be captured during interacting with the device and manipulated in a certain way e.g. increase a sequence number by one.

This is were the Simulator tab comes into play. Here you can configure label values to be learned during simulation time and even apply formulas to these values or get them from external programs. We will explore the features of the Simulator tab based on the challenge response procedure between a smart home central and a wireless remote control.

## Getting started
First we start as usual by capturing messages with a Software Defined Radio and label the data in Analysis tab (see below).

[[images/simulator_analysis.png]]

