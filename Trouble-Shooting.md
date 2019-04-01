## Overview
There are many parts to the Unreal Engine Voice Attack Plugin, and therefore many possible things could go wrong. While I could never cover all the possible scenarios, I would like to point to a few issues that I came across from time to time. 

## Voice Recognition
1. I had a lot of problems to get Voice Attack to understand me. Being from South Africa I finally realized that my accent was causing many of the issues. I decided to download the UK English voice recognition pack for Windows 10 and that was a major step forward for me. 
2. It cannot be over-emphasized how important it is to train Windows to your voice. Even if you have the most neutral English voice, you still need to do this. The results will be noticeable. 
3. Make sure that in the VoiceAttack Settings you have selected the Voice Recognition option as the system default. I have also found that disabling Adaptive Recognition and Acoustic Echo Cancellation has helped me to be understood. 

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/VoiceRecognitionSettings.PNG" 
alt="IMAGE ALT TEXT HERE" height="400" border="10" /></a>

4. I use a Razer Kraken integrated headphones and microphone. I found that even disabling active microphone noise canceling and ambient noise reduction in the device settings, made an improvement to how well VoiceAttack understands me. 

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/KrakenSettings.PNG" 
alt="IMAGE ALT TEXT HERE" height="400" border="10" /></a>

## VoiceAttack works but Unreal Engine is not receiving the messages
1. Apart from all the other advice on this topic, I would recommend that you download a TCP client like https://packetsender.com/ . Using this tool, you can act as the client (VoiceAttack) or server (Unreal), to debug any issues. 
2. Chicken or egg aka who starts first? 
* Your Unreal Engine game must be running before starting VoiceAttack. 
* As you get more comfortable you could start the Unreal Engine game last but then you have to give the voice instruction to Voice Attack of, "Eva listen". This will cause Voice Attack to rerun the initialization routine it does when starting up.
3. Things get busy when the Unreal Game is running and Voice Attack is processing. While the TCP connection is lightning fast there is still a few milliseconds delay between Voice Attack requesting or sending information, and Unreal Engine receiving and replying. 
* To avoid race conditions, limit the amount of logging done in both programs. Excessive logging is almost always the issue if things get lethargic.  
4. Watch both logs for errors, abends, or any other tragic incident. Error processing will slow both programs down. 
5. Understand the architecture: Unreal engine can only reply to VoiceAttack. That means if Unreal Engine wants to communicate something, you will have to cache that in some form until the next VoiceAttack request comes through and then send everything you wanted to send to VoiceAttack at once. The VoiceAttack actor in the sample project does that by maintaining a JSON Array that is updated with all messages and then sent at the next reply. 

## VoiceAttack issue multiple commands at the same time
1. Make sure you read the VoiceAttack documentation. On every command, there is an option to wait for the result or not. If you find too many commands messing up things on the Unreal side, add the "Wait for completion" option on the VoiceAttack command. 
2. If you decide something is not working well on the Unreal side and you stop the game from running, VoiceAttack might not know that. The sample project has a last desperate attempt on the End Game event to try to get a "Stop processing" command through to VoiceAttack, but that does not always work. If you see the VoiceAttack log continues to scroll, simply give the "Stop processing" voice command and VoiceAttack should stop. If that is not the case, clicking the Edit profile option in VoiceAttack will normally stop all processing. If that doesn't work you will have to restart VoiceAttack. 