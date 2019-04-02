## Overview
This page contains instructions on exchanging information with VoiceAttack, using Unreal blueprints.

## Main loop
As explained in the [[VoiceAttack Plugin Architecture]], communications take place in a loop as shown in this screenshot:

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/MainLoop.PNG" 
alt="IMAGE ALT TEXT HERE" border="10" /></a>

To get messages from VoiceAttack, use the GetMessage blueprint method:

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/GetMessage.PNG" 
alt="IMAGE ALT TEXT HERE" border="10" /></a>

Once you receive the message you need to parse out the values using the provided JSON blueprint methods. In the sample VoiceAttack actor, the ProcessVACommand event in the main Event Graph contains the logic to do this. 

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/ProcessVACommand.PNG" 
alt="IMAGE ALT TEXT HERE" border="10" /></a> 

Messages will always end with <EOF> and needs to be stripped off. After that, use the VoiceAttackParseMultiple node to parse the message:

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/VoiceAttackParseMultiple.PNG" 
alt="IMAGE ALT TEXT HERE" border="10" /></a> 

The results can be processed in a loop. VoiceAttack will send several pairs of "VACommand" and "VAText" JSON fields. This image shows how to extract that:

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/ProcessJSONArray.PNG" 
alt="IMAGE ALT TEXT HERE" border="10" /></a> 

The following node shows the typical commands that VoiceAttack will send:

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/VACommands.PNG" 
alt="IMAGE ALT TEXT HERE" border="10" /></a> 

