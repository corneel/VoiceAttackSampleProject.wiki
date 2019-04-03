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

Messages will always end with `<EOF>` and needs to be stripped off. After that, use the VoiceAttackParseMultiple node to parse the message:

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/VoiceAttackParseMultiple.PNG" 
alt="IMAGE ALT TEXT HERE" border="10" /></a> 

The results can be processed in a loop. VoiceAttack will send several pairs of "VACommand" and "VAText" JSON fields. This image shows how to extract that:

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/ProcessJSONArray.PNG" 
alt="IMAGE ALT TEXT HERE" border="10" /></a> 

The following node shows the typical commands that VoiceAttack will send:

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/VACommands.PNG" 
alt="IMAGE ALT TEXT HERE" border="10" /></a> 

The following image shows what the VoiceAttack HeartBeat looks like:

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/SampleVAJSONMessage.PNG" 
alt="IMAGE ALT TEXT HERE" border="10" /></a> 

Once you have processed the command you can send the reply using the SendMessage node as shown in the TCPWrite event in the VoiceAttack actor. 

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/TCPWrite.PNG" 
alt="IMAGE ALT TEXT HERE" border="10" /></a>

The reply also needs to be in JSON format and the schema that the VoiceAttack plugin use is similar than the VoiceAttack schema. The following image shows a partial JSON message from Unreal to VoiceAttack. All messages must include an element called "UECommand" as well as an element called "UEText".

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/SampleUEJSONMessage.PNG" 
alt="IMAGE ALT TEXT HERE" border="10" /></a> 

By using this kind of schema, the types of messages that are exchanged using the VoiceAttack plugin can be extended without any changes to the plugin code. 

On the VoiceAttack side the C# module will parse out the elements and give control to a VoiceAttack command called "UEWorker". The code of this command is shown below.

``` 
Write [Blue] 'UEWorker: Received from UE:' to log
Write [Blue] 'UECommand: {TXT:UECommand}' to log
Write [Blue] 'UEText: {TXT:UEText}' to log
Write [Black] 'UECourse: {TXT:UECourse}' to log
Write [Black] 'UESpeed: {TXT:UESpeed}' to log
Write [Black] 'UEElevation: {TXT:UEElevation}' to log
-------------------------------------------------------------------------------------------------------------------
Begin Text Compare : [{TXT:UECommand}] Equals 'HeartBeat'
    Write [Blue] 'HeartBeat received from UE' to log
    Execute command, 'Heartbeat'
    Exit Command
End Condition
-------------------------------------------------------------------------------------------------------------------
Begin Text Compare : [{TXT:UECommand}] Equals 'Say it'
    Write [Blue] 'About to call "Say it" with text: {TXT:UEText}' to log
    Set Text [UEMessage] to [UEText]
    Execute command, 'Say it' (and wait until it completes)
    Exit Command
End Condition
-------------------------------------------------------------------------------------------------------------------
Begin Text Compare : [{TXT:UECommand}] Equals 'Stop processing'
    Write [Blue] 'About to call "Say it" with text: {TXT:UEText}' to log
    Set Text [UEMessage] to [UEText]
    Execute command, 'Stop processing' (and wait until it completes)
    Exit Command
End Condition
-------------------------------------------------------------------------------------------------------------------
Begin Text Compare : [{TXT:UECommand}] Equals 'MissionDetail'
    Write [Blue] 'Mission Name: {TXT:UEText}' to log
    Exit Command
End Condition
-------------------------------------------------------------------------------------------------------------------
Write [Red] 'UEWorker: No suitable command found' to log 
```

## Final thoughts
As can be seen from the logic above - any new command you plan to send to VoiceAttack simply needs to be added to this command. The C# module could have called the commands directly, but using this intermediate command gives an extra level of control to redirect any commands depending on variable values, etc. 

That is it! A JSON schema designed to be highly extendable will allow you to use VoiceAttack with any game. Please have a look at the [[Valuable Math Formulas]] page to see how you could perform your own calculations if you choose to do so. But remember, with the combination of the VoiceAttack plugin and the C# module, these formulas have already been baked into the product. 