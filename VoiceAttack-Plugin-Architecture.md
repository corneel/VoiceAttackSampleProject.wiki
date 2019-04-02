<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/VA.jpg" 
alt="IMAGE ALT TEXT HERE" height="400" border="10" />

1. The default address that the VoiceAttack plugin will listen on is 127.0.0.1 port 8080. This can be changed in the configuration of the ServerControlBP object in the scene. You also need to set the value of the guest actor as can be seen in this image:

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/TCPConfig.PNG" 
alt="IMAGE ALT TEXT HERE" height="400" border="10" />

2. When VoiceAttack initialize it will invoke the C# routine (VAAugEntPlugin.dll), which handles the communication with Unreal Engine. 
3. The ServerControlBP object contains a TCP/IP listener that will listen for requests. 
4. The VoiceAttack actor object in the scene (red cone), listens for incoming messages, parses the JSON messages and executes the requested commands, convert the results into JSON and sends the replies back to VoiceAttack

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/VoiceAttackActor.PNG" 
alt="IMAGE ALT TEXT HERE" height="200" border="10" />