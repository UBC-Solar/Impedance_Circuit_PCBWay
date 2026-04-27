# UBC Solar x [**PCBWay**](https://www.pcbway.com/) Sponsorship for ___ Showcase!
> Below are all the PCBs UBC Solar has sponsored with [**PCBWay**](https://www.pcbway.com/). 
> * ⭐ [**PCBWay**](https://www.pcbway.com/) provides reliable PCB manufacturing and assembly services, offering a wide range of cost-effective options for rapid prototyping and small-volume production. 
> * 🌟 [**PCBWay**](https://www.pcbway.com/) kindly supported all these project with manufacturing and design review! Please visit their site if you need PCB manufacturing or assembly services. 
> * ⭐ There are lots of options for low-cost prototyping and small series production. 
> * 🌟 Their 24/7 support for payments and for reviewing makes our teams production scale rapdiy!


# Author: Deev Shah (Battery Mech)

## Acknowledgment

A huge thank you to **PCBWay** for manufacturing the Impedance Testing Circuit PCB. Their support helped turn this project into a reliable tool that we now use for battery development. PCBWay provides high-quality PCB manufacturing and assembly services that are excellent for rapid prototyping and custom engineering projects.

![Impedance Testing Circuit](render.png)

*Figure 1: Rendered front view of the Impedance Testing Circuit PCB used for lithium-ion cell testing and sorting.*

---

## Overview

The Impedance Testing Circuit was built to test and sort lithium-ion cells before they are assembled into modules for UBC Solar’s main battery pack.

Even cells from the same batch can have small differences in internal impedance. These differences affect current sharing, heat generation, and performance under load. To build more consistent modules, cells with similar impedance values are grouped together.

This PCB was designed to improve repeatability in testing and reduce contact resistance variation between measurements. Compared to temporary wiring setups, the fixed PCB platform gives more consistent results, faster setup time, and a cleaner workflow.

The board interfaces with:

- Individual cylindrical lithium-ion cells  
- A voltmeter  
- An ammeter  
- A function generator  
- Our sorting and binning workflow  

---

## Schematic

![Circuit Schematic](schematic.png)

*Figure 2: Electrical schematic of the impedance testing circuit.*

---

## How It Works

A small AC signal is applied to the cell and the electrical response is measured.

1. A cell is placed into the holder.  
2. The function generator applies an AC signal.  
3. Current is measured through the ammeter terminals.  
4. Voltage is measured across the cell.  
5. Impedance is calculated using:

$$
Z = \frac{V}{I}
$$

Where:

- `Z` = Cell impedance  
- `V` = Measured AC voltage  
- `I` = Measured AC current   

Cells with similar impedance values are then grouped into the same module.

---

## Why the Capacitor Is Used

The capacitor blocks the cell’s DC voltage from feeding back into the function generator while still allowing the AC signal to pass.

This protects equipment and improves measurement stability.

---

## Why Cell Sorting Matters

If cells with different impedance values are placed in the same module, they may share current unevenly and generate different amounts of heat.

This can lead to:

- Higher localized heating  
- Increased voltage sag  
- Reduced module efficiency  
- Faster imbalance over time  
- Lower long-term reliability  

By sorting cells before assembly, we can build modules that are more balanced and consistent.

---

## PCB Features

- Compact single-cell testing layout  
- Clearly labeled terminals  
- Banana plug connections  
- Integrated cylindrical cell holder  
- Mounting holes for bench use  
- Reusable PCB platform  
