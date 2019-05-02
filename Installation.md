## Overview
This plugin will provide an efficient communications bus between Unreal Engine and VoiceAttack. Please follow all the preparations or your results will not be as good as it can be. 

---
### Windows Preparation
* Get a high-quality microphone, preferably a headset with a microphone. 
* Set up your Windows 10 Voice Recognition. This article provides information on how to go about it. https://support.microsoft.com/en-us/help/17208/windows-10-use-speech-recognition
* Make sure to train Windows voice recognition to your voice. 

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/WindowsSpeech.png" 
alt="IMAGE ALT TEXT HERE" height="400" border="10" /></a>

---
### Unreal Engine Installation
* Download the [Epic Installer](https://www.epicgames.com/store/en-US/download)
* Install Unreal Engine 4.22
* Purchase the VoiceAttack plugin for Unreal Engine on the Epic Marketplace (using the Epic Installer)
* Clone this project: [VoiceAttack Sample Project](https://github.com/corneel/VoiceAttackSampleProject) or...
* Download this zip file: [VoiceAttackSamplePro.zip](https://github.com/corneel/VoiceAttackSampleProject/blob/V4.22.0/VoiceAttackSamplePro.zip?raw=true)
* Right-click the .uproject file in the project and select "Generate Visual Studio Project Files"

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/GenerateVSFiles.PNG" 
alt="IMAGE ALT TEXT HERE" height="400" border="10" /></a>

* Open Visual Studio and compile the project
* Start the project using the "VoiceAttackSamplePro.uproject" file

---
### VoiceAttack Installation
* In order for the plugin to work, you have to install a copy of [VoiceAttack](https://voiceattack.com). VoiceAttack is not a free product and you will have to purchase a copy of the software. 
* The files that will be needed for the VoiceAttack customization is located in the sample project in the VoiceAttack folder: "\VoiceAttackSamplePro\VoiceAttack\"
* Location the VoiceAttack product files where it has been installed - typically it is at "C:\Program Files (x86)\VoiceAttack"
* If it does not yet exist - create a folder in this location called "Apps". 
* Navigate into the "Apps" folder and create a folder called, "VAAugEntPlugin".
* Select the folder you just created. Your path in Windows Explorer should now look something like this:
"C:\Program Files (x86)\VoiceAttack\Apps\VAAugEntPlugin"
* Open another explorer window and go to the VoiceAttack Sample Project "VoiceAttack" folder. There you will find a dll called: "VAAugEntPlugin.dll".
* Copy the dll to the "C:\Program Files (x86)\VoiceAttack\Apps\VAAugEntPlugin" folder.

* Start the VoiceAttack product:

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/VoiceAttack1.PNG" 
alt="IMAGE ALT TEXT HERE" height="400" border="10" /></a>

* Click the settings icon (spanner symbol) in the bottom right. Next, select the "System/Advanced" tab:

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/VoiceAttack2.PNG" 
alt="IMAGE ALT TEXT HERE" height="400" border="10" /></a>

* Click the import settings button and choose the VoiceAttackSettings file in the "\VoiceAttackSamplePro\VoiceAttack\" folder in the sample project. 

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/VoiceAttack3.PNG" 
alt="IMAGE ALT TEXT HERE" height="400" border="10" /></a>

* Click OK and then on the main screen pick the option to import a profile:

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/VoiceAttack4.PNG" 
alt="IMAGE ALT TEXT HERE" height="400" border="10" /></a>

* In the "\VoiceAttackSamplePro\VoiceAttack" directory, select the UE4New-Profile file to import:

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/VoiceAttack5.PNG" 
alt="IMAGE ALT TEXT HERE" height="400" border="10" /></a>

* Switch the profile to the imported profile:

<img src="https://github.com/corneel/VoiceAttackSampleProject/wiki/images/VoiceAttack6.PNG" 
alt="IMAGE ALT TEXT HERE" height="200" border="10" /></a>

* Close VoiceAttack for now
* Proceed to the [[Sample Project Test]] page