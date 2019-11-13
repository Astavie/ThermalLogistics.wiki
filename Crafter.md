### Summary

If a [[Requester]] or [[Terminal]] want an item that is not available in the network, they can enlist the help of a Crafter. Crafters pull inputs from the network into the adjacent inventory and wait for it to craft an output. This output is then sent to the Requester or Terminal. Crafters can also request from each other recursively.

### Configuration

The higher the tier of a Crafter is, the more inputs and outputs are available to it, ranging from 2 inputs and 1 output (Basic Crafter) to 12 inputs and 6 outputs (Resonant Crafter). These inputs and outputs are specified by clicking on a slot with an item. The item will not be consumed. A Crafter with inputs will send items to the side it is attached on. A Crafter with outputs expects the attached machine to output at that side.

Starting from the Hardened Crafter, Crafters can contain more than one recipe. These recipes act independently from each other, but they cannot request from each other.

![Reinforced Crafter with 3 recipes](http://g2f.nl/005ew1f)

_Example of a Reinforced Crafter with 3 distinct recipes. This Crafter is attached to a Pulverizer._

### Linked Crafters

If two Crafters are part of the same operation (i.e. they are codependent), the two should be linked. Linking is done using a [[Network Manager]] in linking mode. Crafters can be linked to infinite other Crafters. If one Crafter gets a request, all linked Crafters will also be activated.

### Linking with Multiple Recipes

If Crafter A with three recipes is linked to another Crafter B with just one recipe:
* The first recipes of A and B are linked.
* The second recipe of A is not linked.
* The third recipe of A is not linked.

If Crafter B contains two recipes:
* The first recipes of A and B are linked.
* The second recipes of A and B are linked.
* The third recipe of A is not linked.

In conclusion, only recipes with the same index are linked.

![Diagram of the second situation](http://g2f.nl/0j2x6vl)

_Diagram of two linked Crafters. The blue lines represent recipes that are linked._

### Recipe

![Crafter Recipe](http://g2f.nl/05169tm)

_Recipe of the Crafter_

* 2 Iron Nuggets
* 1 Crafting Table
* 2 Ingots (Iron, Invar, Electrum, Signalum, Enderium)
* 1 Retriever (Basic, Hardened, Reinforced, Signalum, Resonant)

Crafters can be upgraded in a crafting grid in combination with a higher tier ingot.
