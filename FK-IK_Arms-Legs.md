## FK/IK Arms/Legs ##

![fkik armslegs.png](images/2313168099-fkik_armslegs.png)

* FK/IK switch: These buttons show the current FK/IK status of the four limbs. Pressing the button changes from FK to IK (0% or 100% IK influence) or vice versa, and also change which bone layers are visible. 
* IK Influence: Smoothly interpolates between full FK and full IK. Changing these sliders does not change bone layer visibility.
* Snap Arm Bones: Snap the FK arm to the IK arm pose, or the IK arm to the FK arm pose.
* Snap Leg Bones: Snap the FK leg to the IK leg pose, or the IK leg to the FK leg pose.
* Snap FK All: Snap all arm and leg FK bones to the corresponding IK bones. Equivalent to pressing all four Snap FK buttons.
* Snap IK All: Snap all arm and leg IK bones to the corresponding FK bones. Equivalent to pressing all four Snap IK buttons.
* Switch Mode And Layers: Toggle the FK/IK mode and change bone layers after snapping.
* Rotate IK Foot: The reverse IK foot has more degrees of freedom than the FK foot. This option determines the rotation of the IK foot after snapping.

![FK vs IK.png](images/3447950748-FK_vs_IK.png)

The FK/IK switch buttons toggle between full FK (IK Influence = 0.0) and full IK (IK Influence = 1.0). They also toggle the visible bone layers.

![ik influence.png](images/1303113092-ik_influence.png)

With the IK Influence sliders we can interpolate between full FK and full IK. When the IK influence passes 0.5 the label of the FK/IK switch buttons change.

![fkik switch.png](images/796273099-fkik_switch.png)

Eight buttons snap the FK arms and legs to their IK counterparts, or vice versa. 
 
The reverse foot setup of the MHX rig has some redundancy. The pose of the FK foot is determined by one location (FK foot) and two rotations (FK foot and FK toe). In contrast, the pose of the IK foot is determined by one location (IK foot) and three rotations (IK foot, reverse toe, reverse foot). Hence the rotatation of the IK foot is arbitrary. If the Rotate IK Foot option is enabled, the IK foot is rotated (left foot above), but if it is disabled the IK foot is always parallel to the ground (right foot above). The latter behaviour can be useful if we want to pin the foot to the ground in an animation.