## Breakdown and sequence of joints within a single OSC message

Joints are sent as in a single message with a sequence of floats. For an OSC message address pattern ending with `allPositionAbsolute`, there are 24 (joints) x 3 (xyz-position) floats delivered in that message. The order of the joints is shown as follows in the numbered list below. 

OSC message address pattern ending with `allAbsolute` includes both absolute position and rotation angle for each joint, the number of floats delivered with one message is 24 (joints) x 6 (xyz-position and xyz-rotation).

```
0. Hips
1. RightUpLeg
2. RightLeg
3. RightFoot
4. RightFootEnd
5. LeftUpLeg
6. LeftLeg
7. LeftFoot
8. LeftFootEnd
9. RightShoulder
10. RightArm
11. RightForeArm
12. RightHand
13. LeftShoulder
14. LeftArm
15. LeftForeArm
16. LeftHand
17. Head
18. HeadEnd
19. Neck
20. Spine3
21. Spine2
22. Spine1
23. Spine
```
