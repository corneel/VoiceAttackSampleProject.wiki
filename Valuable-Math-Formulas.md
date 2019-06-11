## Overview
When you decide to control a game remotely, like we demonstrated with the VoiceAttack plugin, you quickly become aware of how blind you are. Unreal Engine makes some actions very easy, especially in Blueprints. But that functionality is not available and giving access to something as low-level as a single blueprint node would cause a hysteric storm of messages between the two products that will inhibit performance. So... we are down to the math fighter pilots learn to do in the cockpit. Here are a few useful formulas in C# - the language you will have to use in VoiceAttack, either as a plugin or inline code. 

1. Calculate a course:
If you have waypoints in a mission like the Sample Project provides in the form of Unreal splines, then you have to figure out how to use a 0-to-360-degree system inside Unreal Engine that works with a -180-to-180-degree system. The following formula will calculate the course that must be set using the current (2D) location, and another set of X and Y values. 

        double RealCourse = (float)((Math.Atan2((Y2 - y1), (X2 - x1)) / Math.PI) * 180f);
        if (RealCourse < 0) RealCourse += 360f;

When you send that direction to Unreal Engine you will have to convert back to its system. Have a look at the "Autopilot Adjust Direction" function in the Flying_BP_Ship actor in the sample project. 

2. Calculate distance in three-dimensional space:
When you have to decide which enemy is closest, you have two sets of 3D vectors. This formula will calculate the distance between those two points. 

       double Distance = Math.Sqrt(Math.Pow((x2 - x1), 2) 
          + Math.Pow((y2 - y1), 2) + Math.Pow((z2 - z1), 2));

Remember, if you get stuck, there are lots of resources on the web - including [Wolfram Alpha](https://www.wolframalpha.com/) - a superb math engine that also shows the steps (formula) of solving a problem. 


