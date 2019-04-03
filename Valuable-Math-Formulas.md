## Overview
When you decide to control a game remotely, like we endeavor to do the VoiceAttack plugin, you quickly become aware of how blind you are. Unreal Engine makes some actions very easy, especially in Blueprints. But that functionality is not available and giving access to something as low-level as a single blueprint node would cause a hysteric storm of messages between the two products that will inhibit performance. So... we are down to the math fighter pilots learn to do in the cockpit. Here are a few useful formulas in C# - the language you will have to use in VoiceAttack, either as a plugin or inline code. 

1. Calculate course:
If you have waypoints in a mission like the Sample Project provides in the form of Unreal splines, then you have to figure out how to use a 0-to-360-degree system inside Unreal Engine that works with a -180-to-180-degree system. The following formula will calculate the course that must be set using the current (2D) location, and another set of X and Y values. 

                float X2 = (float)MissionCoordinates[(int)current].LocationX;
                float Y2 = (float)MissionCoordinates[(int)current].LocationY;
                double RealCourse = (float)((Math.Atan2((Y2 - y1), (X2 - x1)) / Math.PI) * 180f);
                if (RealCourse < 0) RealCourse += 360f;


