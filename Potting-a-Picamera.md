This page outlines the process for potting a Raspberry Pi camera (see also [#33](https://github.com/EasternEdgeRobotics/2017/issues/33)). This is an attempt to take the old potting process and implement it with the Raspberry Pi Zero PiCam modules... Future edits will be required.

## Checklist

- [ ]  Replace stock lens with Wide Angle lens

    * Remove the stock lens from the PiCam (unscrewing it with a pair of needlenose pliers; it will feel bad), revealing the square image sensor underneath. 

- [ ] Assemble camera pod

![lens](https://cloud.githubusercontent.com/assets/18233244/21753748/40458cc8-d5c1-11e6-887e-1bf3bf1e7818.png)

    * Install the M12 lens mount over top of the image sensor, using two nylon screws, screwed in from the back.
    
    * Screw the Wide Angle Lens into the lens holder

- [ ] Slide a piece heatsrink over the USB cable, and then solder wires onto required terminals (using previously potted wire/penetrator if pressure test on can has been completed)

    * Apply liquid electrical tape or 5 minute epoxy over the solder joints to prevent bad things from occurring

    * Route the USB cable through the pod in such a way that it isn't touching the sides of the pod and pulling on it won't pull on the connections. 

![solder locations](https://cloud.githubusercontent.com/assets/18233244/21753861/ac1a08b4-d5c3-11e6-866c-162b1738c8b6.jpg)

![copy of img_20160204_183853862](https://cloud.githubusercontent.com/assets/18233244/21753963/36741fd0-d5c5-11e6-89a4-e88009288a9d.jpg)

- [ ] Cut pipe (1.25" ABS) appropriately for lens cylinder
- [ ] Cut new lens on router to fit new lens cylinder
- [ ] Test & Focus camera through new solder connection and USB-Ethernet converter
- [ ] Seal around image sensor, corners of RasPi board , any holes that potting compound may leak through with 5-minute epoxy
- [ ] Let stand for at least 1 hour. Longer is better
- [ ] Seal with potting compound on reverse (not the lens) side using 835 potting compound
- [ ] Let stand for at least 24 hours without being moved
- [ ] Test to ensure focus and functionality
- [ ] Seal lens in place using 5-minute epoxy (with desiccant inside in a non-conductive, permeable bag)
- [ ] Seal front side (lens side) of camera pod using 835 potting compound
- [ ] Pot cable in an M10 (red) penetrator using 835 potting compound (If pressure test on can was not completed prior to Tuesday and a different cable was used) 
- [ ] Let stand for at least 24 hours without being moved
- [ ] Test camera prior to flight