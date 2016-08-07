# Introduction
This framework is made as a tool for **[United Operations](http://forums.unitedoperations.net/)** with the intent of making anyone capable of making missions and to make mission making as easy as possible. I am using this framework as a project to supplement my ongoing candidate in computer science at the university of Copenhagen.

## Code Editor
I highly recommend using a code editor like [**Notepad++**](http://notepad-plus-plus.org/download/). It will help you spot errors in your code by using syntax highlighting. You can download a plugin for Notepad++ that is specifically made for ArmA 3 code but, setting Notepad++ language to **C++** should be sufficient.  
As an alternative you can also use [**Sublime Text**](http://www.sublimetext.com/2) or [**Atom**](https://atom.io/), it also has a plugin for SQF syntax highlighting.

## Important Note
The Arma 3 coding community is riddled with **bad code** based on **guess work** and **trial and error**. So if you need a feature for your mission that is not in the framework, post it on the [**issue tracker**](https://github.com/dklollol/Olsen-Framework-Arma-3/issues) and let me make a framework compatible module, so that **others can benefit** from the feature.

# Framework structure
Overview of the file structure in the framework, also being an index into the framework.
* core
* [[modules|Modules]]
* [[customization|Customization]]
* [[utility|Utility]]
* init.sqf
* description.ext
* preinit.sqf

# Built in features
The following features are currently hard coded into the framework so you will have to work with the framework implementation.
* [[End Screen]]
* [[End Conditions|endConditions.sqf]]
* Spectating
* [[Briefing|briefing.sqf]]
* [[Infantry Custom Gear|gear.sqf]]
* [[Vehicle Custom Gear|vehGear.sqf]]
* [[Time-Limit|settings.sqf]]

# Current modules
This is a list of all the currently available framework modules.

Modules that are ON by default:
* Anti-ND
* Auto track AI assets
* Disconnected player body removal
* Vanilla EG spectator
* Interact menu debug
* JIP Teleport
* Start on safe
* Start with earplugs


Remaining modules:
* End screen
* AI Skill
* AO Limit
* ACRE Babel setup
* Call Mission
* Capture zone
* Mission parameters
* Extract
* Hostage
* Marker control
* Radio channel names
* Radio scrambler
* Setup timer
* Start in parachute
* Start on radio channel
* Start on team color
* Start text
* Task control

___
#***[[Making your first mission|Making your first mission]]***