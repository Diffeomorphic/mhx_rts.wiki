This tool is also intended to stick feet to the ground, but it works on the IK feet and must be used after the animation has been transferred to IK.

![ik-orig.png](images/3105981508-ik-orig.png)

Here are the IK feet after the animation has been transferred to IK. Note that the marker on the right heel is in contact with the floor.

![ik-move-up.png](images/3427386334-ik-move-up.png)

To make sure that the feet are not floating slightly above the floor, move the Z location F-curves slightly up in the graph editor. This will move the feet slightly down in the viewport. Then use the Keep IK Feet Above Floor tool.

![ik-feet-options.png](images/915288575-ik-feet-options.png)

* Left: Keep left foot above floor.
* Right: Keep right foot above floor.
* Hips: Adjust the location of the hip bone (center of mass)
* Markers: Use the marker bones to determine the foot location.
* Start Frame: First frame to adjust.
* Last Frame: Last frame to adjust.
* Glue Feet:
* Ease In/Out:

![ik-above-floor.png](images/1988765965-ik-above-floor.png)

The IK animation is now adjusted so the marker bones stay on or above the floor at all times.

![y-curve.png](images/1029465860-y-curve.png)

Even if the feet are stuck at Z = 0 when the make contact, the feet may still slide in the XY plane. Such problems may be addressed in the graph editor. The F-curve for the Y location is stair-shaped, where the foot makes contact with the floor in the horizontal regions.
Although the stair steps are approximately horizontal, there is a slight slope, which corresponds to skidding in the viewport. We can fix that by scaling the vertical position to zero, and then adjust the endpoints to avoid any discontinuity. Or we may remove the keyframes on the step and only retain the points where the foot should start to move again.

![stick foot.png](images/4096406281-stick_foot.png)

Finally repeat this process for all other stair steps, for the X location, and for the other foot. The feet should not be skidding anymore.