### Summary

If a [[Requester]] or [[Terminal]] wants an item that is not available in the network, they can enlist the help of a Crafter. Crafters pull inputs from the network into the adjacent inventory and wait for it to craft an output. This output is then sent to the Requester or Terminal. Crafters can also request from each other recursively.

### Configuration

The higher the tier of a Crafter is, the more inputs and outputs are available to it, ranging from 2 inputs and 1 output (Basic Crafter) to 12 inputs and 6 outputs (Resonant Crafter). These inputs and outputs are specified by clicking on a slot with an item. The item will not be consumed. A Crafter with inputs will send items to the side it is attached on. A Crafter with outputs expects the attached machine to output at that side.

Crafters have a whole bunch of functionality, so let's take them one step at a time.

### Basic Crafter

![Basic Crafter GUI](https://user-images.githubusercontent.com/7745457/124737810-9c55a600-df18-11eb-853b-f2d7359fee20.png)

In the Basic Crafter, you will be able to see two buttons: the link button and the enable/disable button. Instead of using Redstone Control, crafters are enabled and disabled with a simple button. This is so you can easily disable and enable all crafters linked to each other at the same time.

If two Crafters are part of the same operation (i.e. they are codependent), the two should be linked. Linking is done by clicking on the link button with your [[Network Manager]]. Crafters can be linked to infinite other Crafters. If one Crafter gets a request, all linked Crafters will also be activated. If you need to link a whole bunch of recipes at once, there is also a “bulk linking mode” on the Network Manager that  will link the 1st recipe of crafter A to the 1st recipe of crafter B, the 2nd recipe of A to the 2nd recipe of B, etc.

Finally, there are the input and output tabs. These tabs give a peek into the internal memory of the crafter. The input tab tells you what the crafter is requesting and where it expects it to come from, and the output tab tells you what the crafter expects to output. Disabling and re-enabling recipes resets this internal memory, should anything go wrong.

### Hardened Crafter

![Hardened Crafter GUI](https://user-images.githubusercontent.com/7745457/124739131-e12e0c80-df19-11eb-950b-30b33d462c86.png)

Starting from the Hardened Crafter, Crafters can contain more than one recipe. These recipes act independently from each other, but they cannot request from each other. You can also see another button at the bottom: whether or not recipes should be processed in series or in parallel. To explain the difference between the two, let’s look at the Induction Smelter from Thermal Expansion and the Crafter from RFTools.

The Induction Smelter can only handle one recipe at a time, so it should not get inputs from multiple recipes sent to it at once, as it might get stuck if you do that. That’s there's the option to process the recipes in series: it will only process one recipe at a time until that recipe is done, after which it will move on to the next recipe. The current recipe will be highlighted in green.

The Crafter from RFTools is different. It can handle multiple recipes at once, and so you might also want the Crafter to send all inputs from its recipes at once. To do so, set up the Crafter to process the recipes in parallel.

### Reinforced Crafter

![Reinforced Crafter GUI](https://user-images.githubusercontent.com/7745457/124739362-1175ab00-df1a-11eb-9218-1dcaaebf8c24.png)

Finally, there is sometimes the problem that a Crafter sends too much of one item into a machine, and that there is then no more room left for the other inputs. To remedy this, there is now a new option in the Crafters: max stack size. This works the same way as it does in the Retriever and Requester: it limits the number of items it will send into the machine per item type. For the Basic and Hardened Crafters, this is set to 64. 

### Recipe

![Crafter Recipe](https://user-images.githubusercontent.com/7745457/124740072-b6908380-df1a-11eb-9a09-ff245c32926b.png)

_Recipe of the Crafter_

* 2 Iron Nuggets
* 1 Crafting Table
* 2 Ingots (Iron, Invar, Electrum, Signalum, Enderium)
* 1 Retriever (Basic, Hardened, Reinforced, Signalum, Resonant)

Crafters can be upgraded in a crafting grid in combination with a higher tier ingot.
