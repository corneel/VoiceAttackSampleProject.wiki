## Overview
The sample project provides an actor class called MissionSpline1. Three instances of this actor exist in the main scene. 

## Mission Settings
The following settings can be set of missions:
1. Starting Speed - how fast the game should fly for the first 80% of the mission. 
2. Final Speed - the desired speed at the end of the mission. The speed will only be adjusted from the starting speed in the last 20% of the mission. 
3. Mission Name - what the mission will be known as to Unreal Engine and VoiceAttack.
4. Navigation Point Length - The distance between navigation points. The more twisty the mission is, the more navigation points you will have to provide to enable the craft to calculate the right course in time. 
5. Show Guide - Whether you want the mission path to be lined with colored spheres. 
6. Trace - The mesh that should be used to line the course if the option on the previous option is true. 

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/MissionSpline.PNG" 
alt="IMAGE ALT TEXT HERE" border="10" /></a> 