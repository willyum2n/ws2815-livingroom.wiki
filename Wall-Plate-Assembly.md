## What you will need:

Parts: (Look at main README for link to purchase)
* 3D Printed Wall Plate
* (Optional) Filler Material for Wall Plate to make it nice and smooth
* (Optional) Paint to finish the plate. (I'll be using black to fill the recessed writing, and white for the plate itself)
* (Optional) Many grits of Sandpaper to smooth out the filler
* (Optional) Varnish to seal your paint job so it stands the tests of time
* 8P8C Modules
* Rotary Encoder
* Momentary Switch

Tools:
* Diagonal Cutters and/or wire stripper
* Soldering Iron
* Solder
* Liquid Flux


## The Wall Plate
This plate is a Single Gang Jumbo sized plate. You'll need to download my STLs and alter them if you want something else (Or go for it! and make your own).

1. Print out the Wall Plate. This takes about 7 hrs on my Prusa i3 MK3S.
1. (Optional) Apply finish work to the plate. This is where you can spend a LOT of time. The first thing I'm going to do is fill/pour the recessed lettering with Black enamel paint to bring the lettering flush with the surface. Once this is dry, the paint will have shrunk into the part, I'll continue to fill this up and let it dry until it is full or slightly proud of the surface. Next, I'm going to use a white filler (TBD) on the front of the plate to fill all printing imperfections and then sand this down. I'll continue sanding with finer and finer grits until I'm satisfied with the surface finish. Once the color is right, I'll seal the work with a clear coat to preserve this work.

## Wire up the Rotary Encoder (RE)
This can be done stand-alone without being mounted in the Wall Plate. You have 2 choices when connecting the Rotary Encoder to the 8P8C module. Pick only one of the following:
1. Put Female Header pins on the wires for a non-perminent connection to the RE
    * You will need more supplies and tools for this which I have not detailed
1. Solder the wire directly to the RE's leads (The method I will be using)
    * Cut off the white connect from the 8P8C module and strip all the wires to reveal about 5mm of wire
    * Pre-tin this wire the leads on the RE
    * Solder the wires to the RE:
        * Black  to RE's GND Pin
        * Blue   to RE's + Pin
        * White  to RE's SW Pin
        * Yellow to RE's DT Pin
        * Green  to RE's CLK Pin
1. Install the RE into the Wall Plate
    * Remove the knob from the RE. Do this by grasping the knob and pulling directly away from the RE's circuit board with strong but slow pressure. It should pop off.
    * Remove the Nut and washer that was probably already on the shaft of your RE
    * Starting at the backside of the wall plate, Push the RE into the wall plate. There is a recessed rectangular hole in the back surface of the wall plate that allows the RE's "register foot" to sink into the plate. Line up the "register foot" with the rectangular hole and fully seat the RE to the back of the plate ***(TODO: This is worded poorly...fix this)***
    * On the front of the wall plate, add the washer and then the nut to secure the RE.
    * Add the knob back on to the RE to finish the RE

## Wire up the Momentary Switch (SW)
***Important: *** You need to install the SW into the wall plate ***BEFORE*** you solder the wires to it.

    * Remove nut and washer from the SW
    * From the Front of the wall plate, push the SW into the plate
    * Secure the SW by adding the washer and nut to the switch
    * Solder the wires to the SW (This is a SPST momentary switch. It is not polarized):
        * Orange to one terminal
        * Brown  to the other terminal

## Fit and Glue the 8P8C module into the back of the wall plate
This wall plate was designed to directly accept the 8P8C module. There is a square socket fashioned in the 3D part that will directly accept the 8P8C without glue. However, I will be glueing mine in to make it solid. Regular old cyanoacrylate (super glue) is all you need.

## Congrats!
You have built a fully functional wall plate! You will want to run a CAT5 cable to the electrical box (Low Voltage would be the correct box for this application). Terminate the CAT5 cable using the 568B standard (NOT THE 'A' Standard), and then plug it into the 8P8C jack on the wall plate. Using regular wall plate screws, screw this into the box.

You are done with this assembly 