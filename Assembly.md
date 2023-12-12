# Assembly
In this section we will explain the aditional changes and problems we found following the [chillibasket's blog](https://wired.chillibasket.com/3d-printed-wall-e/) and reescalating it to less than half of the original size.

Mainly we found problems with the size of some pieces that were too small to print and manipulate and the change of the motor model which made us redesign from almost scratch a few pieces.

Also note that most of the printed parts might need to be sanded to make them fit with each other, due to the limited resolution of the 3D-printer.

## Motors
In our case, for the wheels we chose the servomotor model SG90, but usually that model only rotates 180º, so in order to use it as a 360º motor we had to open it and modify it in the inside to make it turn 360º. [Here](https://www.youtube.com/watch?v=4Z-j6bUJTQ8) is the link to a video we used as a guide.

## Wheels
### Parts to print
![Wheel-parts](https://github.com/jmvalverde2020/Mecatronica-Proyecto/assets/90764430/2ee6b370-cea3-4354-b2ff-de74f1c7e45a)

These are the parts we need to print for both wheels.

The "x4" means we need 4 of that part and the "2/4" means that we have 2 out of 4 printed.
 
- [x] Wheel-back x4
- [x] Wheel-front x4
- [x] Wheel-top x8
- [x] Wheel-gear-driven x2
- [x] Wheel-gear-motor x2
- [x] Wheel-axle-notched x6
- [x] Wheel-axle-back x2
- [x] Wheel-axle-spacer x8
- [x] Wheel-frame-left
- [x] Wheel-frame-right
- [x] Wheel-frame-addon x2
- [x] Motor-cover-aux-left
- [x] Motor-cover-aux-right
- [x] Motor-cover-cable-left
- [x] Motor-cover-cable-right
- [x] Motor-extender x2

### Redesigning the motor covers

As we said in the welcoming, some of the parts were redesigned by us to make them fit with our components.

Some of these parts are the motor covers which were designed to fit servo motors Sg90 using FreeCAD.

We started by modifying the original covers merging them with a box able to fit the servos and making sure that it still aligns with the other parts.

Then, we realised that the rotor of the servo was too short so we had to design an extender, for that reason, we needed to extend the arms of the cable part to have enough space.

These are the resulting parts:

![Motor-cover-cable](https://github.com/jmvalverde2020/Mecatronica-Proyecto/assets/90764430/5c50061f-90b6-411e-90b9-6ed0e2cf7f46)

![Motor-cover-aux](https://github.com/jmvalverde2020/Mecatronica-Proyecto/assets/90764430/7f935fd6-cd0c-4af4-8017-fd5cdeb4e73b)


### Designing motor extender

Because we wanted Wall-E to be as small as possible, and because the servo motors are so much wider than the original-used motors, we had to design an extender to transport the movement to the gear that moves all the wheel.

This is how it looked:

![Motor-extender](https://github.com/jmvalverde2020/Mecatronica-Proyecto/assets/90764430/41b05436-bcc9-4bc8-ae66-bbcf2132df0b)


### Printing the tread

Again, the small size was an issue. With the impossibly tiny pins and plates, we couldn't make the tread. So, after many tries, the solution was to again redesign a piece now merging all the plates and pins like a strap, so we only had to connect the first and the last one.
For this piece we also decided to go with a flexible PLA so it was more malleable and also had more grip.

The result was surprisingly good.


## Body

For the body we only have 6 parts (each face of the body because it's like a cube) and they were big enough so we didn't found problems with rescaling.
We only had to enlarge the screws holes in the bottom part.

### Parts to print
 
- [x] body-back
- [ ] body-bottom
- [x] body-front
- [x] body-front-pins-x2
- [x] body-front
- [x] body-left
- [x] body-right
- [ ] body-top

