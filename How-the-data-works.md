How the data works

Everything lives in one file, index.html.

Source

Numbers come from the [ARC Raiders Wiki](https://arcraiders.wiki/) (CC BY-SA 4.0). Each material page there has a "Recycled from" table listing the source item, the recycled quantity and the salvaged quantity.

Recycle vs salvage
Recycle is breaking an item down at the workshop.
Salvage is breaking it down inside a raid. The two quantities are different, so the site has a toggle.
Materials loaded

Metal Parts, Plastic Parts, Rubber Parts, Chemicals, Fabric, Wires, ARC Alloy, Oil and Canister.

Partial vs confirmed

Items that also break into materials we have not loaded yet are marked partial: the site only shows the materials it knows about.

Where it is in the code
TABLES: one block per material, lines like Item|recycledQty|salvagedQty (- means none)
EXTRAS: recycle-only lines like Item|Material|qty
NO_RECYCLE: items the wiki lists as "Cannot be recycled"
UPDATES: the update history entries When two wiki pages disagree, the newer page wins.