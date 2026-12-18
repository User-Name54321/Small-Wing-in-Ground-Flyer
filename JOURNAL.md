---

title: "Small Ground Effect Flyer"

github: "https://github.com/User-Name54321/Small-Wing-in-Ground-Flyer"

description: "A prototype remote-controlled ground effect aircraft designed to act as a testbed for stabilization and aerodynamic tests."

created at: "2026-12-10"

total_time: "6h"
---

# December 10, 2026: Started Basic Fuselage Design
<!-- fabricate:entry 5875 -->

Today I started creating the basic fuselage shape for my flyer. I intend to split the fuselage between different parts due to my 3d printer's size restrictions, but I also want the different components to be modular in order to allow for updates and improvements. 

This component is a wing section of the fuselage. The wings will attach to roughly the bottom part of the module, with dowels (probably) holding them in place. The large holes will eventually allow for control mechanisms to pass to the control surfaces.

Because Wing-in-Ground aircraft usually have stubbier wings, I think I will likely double up on this module and place two of them right next to each other. I can then design two wing parts which can mesh together but still fit in these same slots.


![](https://fabricate.hackclub-assets.com/4fd2420342479883c8523d4f0e2a19ef9e385745b1e337e51c6ffeca5fd6a210/image-png/image.png)

**Total time spent: 1h 30m**

# December 13, 2026: Fully Created Basic Fuselage
<!-- fabricate:entry 6223 -->

Today I completed the basic fuselage design of the craft. It currently looks very bad (which is alright-ish) and needs a few more tweaks (like assembly holes), but this shape should vaguely work. Both ends are very symmetrical because I got sort of lazy and didn't want to make another complex freeform section. To model them, I used SolidWorks' "lofted surface" tool to combine multiple sketches into a single piece.


I also added mounting holes to the inside of the fuselage, though they will most likely be primarily for electronics rather than the main structure of the craft. I was thinking of using foaming PLA to print the overall fuselage, which is usually weaker than normal PLA, so I can't rely on it to hold itself together. I'm not sure if I will use something like a carbon fiber rod or some other support structure to hold it together. My choice really depends on whether I can get a good print quality with foaming filament, because if not I might have to switch materials.

![](https://fabricate.hackclub-assets.com/b10e39d073e46ddf64e941e160944ec9188dac46d02ae64485e5cee59167603b/image-png/image.png)

Here are a couple of complete views.
![](https://fabricate.hackclub-assets.com/255f1d9aa19400e134617753ae489a23f18e8bfc579837e8c13d2b946452ef6c/image-png/image.png)
![](https://fabricate.hackclub-assets.com/9c439eac842f4b606aa66b1a5a58a3344ac79973edbab532f66351f3565198d0/image-png/image.png)

I also started laying out a simple PCB which I will use to mount the flight controller, as well as to connect the different sensors and control surfaces. However, I didn't make any extremely significant progress.

**Total time spent: 3h 30m**

# December 17, 2026: Flight Controller PCB Prototype Created
<!-- fabricate:entry 6732 -->

Today (and over the past few days), I started thinking about how I want to manage the control surfaces and flight control of my craft. 
I'm thinking that I will use an ESP32 microcontroller (which I already have on hand) to communicate with whatever controller I decide to use, and also to control the servos which will operate the control surfaces. I want to try to make this PCB as cheap as possible, so I tried to make it as small as possible. However, this really didn't work. I also forgot to add mounting holes until afterwards, though I think they are in an alright spot.
I added connections for a hall effect sensor and an airspeed sensor, because they would make it easier to manage semi-autonomous flight. However, the airspeed sensor is quite expensive, so I'm not sure if I will end up installing it.

![](https://fabricate.hackclub-assets.com/edb5bdb0e7490fc8a498e25255831d6637849d796041933174da047c4530f5d2/image-png/image.png)
![](https://fabricate.hackclub-assets.com/020144282f30bac08156f7c85a520ea4d5d846be851f8dc96813b4db91e3743b/image-png/image.png)

**Total time spent: 1h**
