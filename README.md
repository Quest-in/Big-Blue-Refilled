# Big-Blue-Refilled
The True Continuation of Big Blue by yours truly. With the Enlisted help of Ty (Tyb_NC), Noedel, Raf Protogen, and Andrew.
A full revamp of the old Glenn, updated to fit my modern standards and the lessons I have learned in that rough year since the original.

*True Support, Actual Aero, Actual Balancing, Optimization, My Own Engines, Sounds, Textures, RO/SOL/Quarter Scale Support from the Start.* **Everything Improved**, and actually worthy of the time and effort.

# Notes

- Do not EVER download the repository, you'll be missing the plugin and the mod won't work properly, keep on the releases tab unless you know what you're doing (if you need to ask you do not)
- RS2 does not have a specific interstage, it is specific to whatever vehicle your using, its designed in game to be slap on.
- In Stock or 2.7x landing should target about 2k-3k units of Ox after reentry for optimal descent and landing.

_______________________________________________________________________________________________________________________________________________________________________________________________________________________

# IF YOUR GAME CRASHES PLEASE READ

## If you are experiencing crashes, there are a few possible reasons I will quickly go over

1. Something with DDS Texture Converter or in the pipeline, is for some reason killing everything, this is an issue that **affected me DURING DEV** and is likely still an issue. I think this may just be down to how many dds files there are (I am aware this is meant to effect PNGs, but this for some reason kills the game when on), which I understand is absurd, but turning it off does remedy the load crashing. (In KSPCommunityFixes, go to PluginData, go to PNGTextureCache, and change textureCacheEnabled = blank to false. And delete a cache folder if present, this may change your load time slightly, but trust me on this stability improves if THIS is the reason your game is dying)

2. Having 1000000 Mods, with several that are out of date or no longer supported 100% will cause issues that aren't BBR's fault. If your game is already unstable, or is nearing that point, and BBR just happens to be what pushes it over the edge, that's not really it's fault. Please check your mod list before fully blaming BBR for the crashes, please for the love of god prune your mod lists from time to time, 400 mods isn't exactly stable 😭

3. Missing Dependencies, likely wont cause crashes outright, but it can be a part of it.

4. NVIDIA GPU users, in a fairly recent driver update, NVIDIA turned off your shader cache. Look up how to on Google, its very simple to check in Nivida Control Panel. But this shit has 100% been causing crashes.

5. If all else fails, ***REPORT THE ISSUE***, do not complain about crashes and just *not say anything* literally nothing can be done if I don't get logs or reports.

5a. If you install Retooled it will likely work a lot better, so keep that in mind to.

### Alright End of PSA

_______________________________________________________________________________________________________________________________________________________________________________________________________________________
## Trello: https://trello.com/b/d6p0h0p9/questins-wardrobe

## Discord Server: https://discord.gg/JfuYbWAxxB

## Dependancies
- Module Manager
- B9PartSwitch
- Animated Decouplers
- Resurfaced
- KSPCommunityPartModules
- KSPCommunityFixes
- CommunityResourcePack
- Waterfall
- Simple Adjustable Fairings
- Depthmask

## Recommended Mods
- Trajectories
- MechJeb2
- KJR (Kerbal Joint Reinforcement)
- SEP (Home of the Cluster Module and from the person we love Kari <3)
- Gravity Issue
- F3's GSE
- Conformal Decals
  
## Changelog
### v1.0.0:
- New Glenn 7x2
- BE-4
- BE-4 Cluster
- BE-3U
- RS2
- JE-Spike

### v1.0.1:
- GS2 Bugfixes
- Added Block 3 engines

### v1.0.2:
- RCS Hotfixes

### v1.0.3:
- Sound fixes

### v1.0.4:
- RSS/NonRO is now properly supported!
- Official Craft Files.
- All in use engines have had their thrust and ISP numbers tweaked (Re-place the engines on your saved craft if you want this to apply!)
- BE-4 Mass slightly increased.
- BE-4 Cluster now properly switches ISP
- BE-3U subtype adjustments to better fit the real life progression of the engine.
- BE-3U variant for theoretical design spec thrust so people can deliver 45t to Leo if they want.
- BE-8 name changed to BE-S
- Sound Updates
- Yellow flavor text fixed on some descriptions.
- Proper Realnames configs for RS2.
- Proper Realnames support for switcher descriptions.
- (RSS/NonRO) Switcher descriptions updated to match real thrust numbers.
- (RSS/RO) Configs updated to support the Block 3 engines.

### v1.1.0

New Glenn 7x2
- Full Texture Revamp
- Reworked GS2 Prop Level
- Full Vehicle Masses Refined
- Added Silver COMET
- Added White Composite
- Added Black Composite
- GS2 Collider fixes

Engines
- Updated Engine Configs Further
- Carbon-Phenolic Composite Nozzle switches on BE-3U and BE-4
- Plumes Refined + BE-3U Updated to a more stockalike style
- BE-7
- Mass Refined
- Added AO Mapping to all Engines

New Glenn 9x4
- First Addition
- 9x4 Landing Legs
- GS3 "Icaurus"
- New Cluster for 9x4
- Added Silver COMET
- Added White Composite
- Added Black Composite

RS2
- Full Texture Revamp
- Added an RCS switch
- Added a Monoproellant Subtank Switch

Blue Moon Mk1
- First Addition
- Includes SystemHeat Radiator 

Decals
- Added Conformal Decals as a soft dependency
- Added Decals for 9x4, Booster Names, Logos, Fairing Decals, etc

Patches
- Refinements to RSS/Non RO
- Refinements to RO
- Real Names fixes + additions for all new parts
- Added VABO Compatibility across the board
- Added SystemHeat Compatibility across the board
- Added CryoTanks Compatibility across the board
- Added "Silly Names" patch (Located in Extras)
- Added BetterRCS "skipper" patch for all BBR parts with RCS
- Added Firefly "skipper" patch for visual sake
- Added Propellant Subcooling Switches to 7x2 GS1 and GS2
- Added B9PartSwitch fuel switches to GS1 and GS2 across 7x2 & 9x4

Notes
- GS3 and Blue Moon Mk1 have their RCS disabled on default, you will need to activate them in the PAW (right click) menu
- We are aware of the unfortunate massive increase in file size. This will slowly be resolved over time. Sorry for the incovence.
- Removed Evil Larry


## Plans:

### v1.2.0: New Shepard, Blue Ring, Tanker, Blue Moon MK2 Alpha

### v1.3.0: Original Blue Moon MK2, Original 7x2 Design, "Satellite Dispensing System", BO Bionic Space Vehicle, BO Old Commercial Crew Thingy LV

### v1.4.0: LC-36, TE, Re-envisioned Pad (Post May 28th "Incident"), PM2 

## Credits

Main Models and Textures: Questin

Plumes (Not Free to Take or Adapt): Andrew and some workings from Sanchez

Decal Sheet: Noedel

RO Config-in: Ty

Helping Hands: Kari, Ty, and RAF Protogen, Composer, Recoleto, and Sanchez (Sancheese)

Cluster Module Lent by Kari <3


## License

Below listed are regulations specific to Big Blue Refilled (BBR):

All Models and textures (.mu, .png) are STRICTLY distributed under All Rights Reserved

You may NOT redistribute any of these assets under any condition.

You may MODIFY assets for your OWN preference; you may not redistribute, Refer to License Right 1.

You may NOT use property of any texture or model in your own project. e.g Copying and pasting exact verticies or models within the MU into your own project.

If you violate any of these said rights, it MAY or MAY NOT resolve in legal action and/or a permanent ban from QSM and other supporting mod developers

Let all assets that were strictly transferred to Big Big Refilled receive license rights from their respective owners

