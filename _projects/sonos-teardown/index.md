---
layout: post
title: Capstone Senior Design Project
description: Unmanned Aerial Vehicle technology has matured rapidly over the past decade, opening the door to applications that extend well beyond traditional military and commercial use cases. One area that stands to benefit significantly is environmental management, where the ability to access remote terrain, cover large areas efficiently, and operate without risk to a human crew addresses challenges that conventional methods struggle to meet. The United States Forest Service faces two such challenges, the need to accelerate reforestation in burn-affected and degraded areas and the need to maintain reliable radio communication infrastructure in disaster-impacted regions where terrain and destruction limit ground-based options. My roles for the year long project were the control and stability lead and the manufacturing lead for STAR.    
skills: 
  - SolidWorks
  - Fusion 360 CAM
  - MATLAB
  - Athena Vortex Lattice (AVL)
  - CNC Machining
  - Soldering

main-image: /10ftRenderReal_Beauty.png
---
# STAR:
{% include image-gallery.html images="BETTER FINAL 10ft Render_Beauty.png" height="400" %}

---
## **Stability Analysis:**

I utilized the Athena Vortex Lattice (AVL) software was used to determine the stability of the UAV; where its dimensions, weight, CG, and the potential flight conditions the UAV would face were inputted into. From here, various tests were conducted such as differing sideslip angles, angles of attack, and bank angles. The results were examined and I suggested different redesigns to make the UAV more stable. One such major modification that I suggested and was implemented was the addition of 5 degrees of dihedral to the wings, which greatly helped the spiral stability of our UAV.  


### **AVL Setup Files:**
{% include image-gallery.html images="AVL Setup.png" height="400"  %}
Above is the setup file for the 10 foot wing configuration. It contains the wing span, chord length, airfoil shape and when adding dihedral the height of various points along the wing utilizing the Z value.

{% include image-gallery.html images="Mass File Example.png" height="400" %}
Above is the mass file for the 10 foot wing configuration. After the UAV had been fully built I went and measured the weight of all the components and inputted them into the AVL mass file. Simultaneously, I utilized SolidWorks to ensure there was not a weight discrepancy and used the CG location based from the nose of the UAV and the moment of inertia of each part and inputted those as well. 

### **6 Foot and 10 Foot Wing Configurations:**
{% include image-gallery.html images="AVL 6ft VV&T.png, AVL VV&T.png"  %}
Here is the UAV modeled in AVL in its 6 foot and 10 foot wing configurations.


### **Stability Results:**
{% include image-gallery.html images="6ft AVL Results.png, 10ft AVL Results.png" height="400" %}
6ft and 10ft AVL Stability Results respectfully.

---
# Part Designs:

## **Control Surface Gear Mechanism:**
{% include image-gallery.html images="CS Gear ASSM.png, CS Gear ASSM Closeup.png"  %}
Above is the control surface gear mechanism developed to allow internal actuation of the ailerons, improving aerodynamic efficiency of STAR. After calculating potential aerodynamic forces acting upon the ailerons and considering a factor of safety of ~2, the MG995 servo was chosen to supply sufficient torque for complete actuation. Gears mounting to the servo and to the aileron were 3D printed along with servo housing for mounting purposes. A GT2 belt was chosen to drive the mechanism.

## **Aileron Gear:**
{% include image-gallery.html images="CS Gear.png"   %}
The aileron gear was designed to fit in between the manufactured aileron ribs with a 0.1mm tolerance on both ends, which allowed the gear to be epoxied into the aileron. It was 3D printed out of acrylonitrile styrene acrylate (ASA) filament for its robust durability and weather resistances, such as UV radiation and temperature.

## Servo Gear:
{% include image-gallery.html images="Servo Gear ISO.png, Servo Gear Side.png"   %} 
Similarly to the aileron gear, the servo gear was 3D printed out of ASA filament and had similar tolerances. A counterbore hole was added to allow for the servo screw to securely hold the gear in place.







