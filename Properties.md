![properties.png](images/3056462682-properties.png)

### Gaze ###

* [Gaze Follows Head](Properties_Gaze_Follows_Head): The gaze bone follows the head bone rotations.
* [Gaze (Left and Right)](Properties_Gaze): Amount that the eye bones is tracking the gaze bones. 
* [Tongue IK](Properties_Tongue_IK): IK influence for the tongue. Only available if Tongue IK was enabled when the MHX rig was generated.

### Hinge ###

* [Arm Hinge (Left and Right)](Properties_Arm_Hinge): Arm is decoupled from the spine rotation
* [Leg Hinge (Left and Right)](Properties_Leg_Hinge): Leg is decoupled from the pelvis rotation

### Hands And Fingers ###

* [Forearm Follows Hand (Left and Right)](Properties_Forearms Follow Hand): Control FK forearm twist with FK hand twist. It may be necessary to turn this off for correct FK-IK snapping.
* [Long Fingers (Left and Right)](Properties_Finger_Control): The individual finger links are controlled by the long finger bones.
* [Finger IK (Left and Right)](Properties_Finger_IK): IK influence for the fingers. Only available if Finger IK was enabled when the MHX rig was generated.

### IK And Limits ###

* [Rotation Limits](Properties_): Toggle FK and IK rotation limits. It may be necessary to turn these off for correct FK-IK snapping..
* [Ankle IK (Left and Right)](Properties_Leg_IK_To_Angle): Use the ankle bone as IK target for leg IK rather than the IK foot.
* [Arm IK (Left and Right)](FK-IK_Arms-Legs): IK influence for the arms.
* [Leg IK (Left and Right)](FK-IK_Arms-Legs): IK influence for the legs.

### Pole Target Parents ###

* Elbow Parent (Left and Right): Parents of the elbow pole targets.
    * Hand: Parent elbow pole target to IK hand.
    * Shoulder: Parent elbow pole target to shoulder.
    * Master: Parent elbow pole target to the master bone.
* Knee Parent (Left and Right): Parents of the knee pole targets.
    * Foot: Parent knee pole target to IK foot.
    * Hip: Parent knee pole target to hip.
    * Master: Parent knee pole target to the master bone.
    
### Stretchiness ###

* [Arm Stretch (Left and Right)](Properties_Stretchiness): Toggle arm stretchiness. Stretchiness can not be changed for linked assets. 
* [Leg Stretch (Left and Right)](Properties_Stretchiness): Toggle leg stretchiness. Stretchiness can not be changed for linked assets.

### Toes Tarsal Parent ###

* [Toes Tarsal Parent (Left and Right)](Properties_Toe_Tarsal_Parents): Toes are parented to the tarsal bones rather than the foot. Parenting can not be changed for linked assets.