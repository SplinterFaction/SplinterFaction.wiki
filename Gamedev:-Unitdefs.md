From Spring[Jump to navigation](#column-one)[Jump to search](#searchInput)[Development](https://springrts.com/wiki/Gamedev:Main "Gamedev:Main") < [Gamedev:Main](https://springrts.com/wiki/Gamedev:Main "Gamedev:Main") < Gamedev:UnitDefs



## Contents


* [1 Location](#Location)
* [2 Purpose](#Purpose)
* [3 Source](#Source)
* [4 Data Types](#Data_Types)
* [5 Details](#Details)
	+ [5.1 General](#General)
	+ [5.2 Resources](#Resources)
	+ [5.3 Sensors](#Sensors)
		- [5.3.1 Cloaking](#Cloaking)
	+ [5.4 Commands](#Commands)
		- [5.4.1 Builder Commands](#Builder_Commands)
	+ [5.5 Builder](#Builder)
	+ [5.6 Movement & Placement](#Movement_.26_Placement)
	+ [5.7 Flanking](#Flanking)
	+ [5.8 Aircraft](#Aircraft)
		- [5.8.1 Advanced Air Tags](#Advanced_Air_Tags)
		- [5.8.2 Flares](#Flares)
	+ [5.9 Transports](#Transports)
	+ [5.10 Categories](#Categories)
	+ [5.11 Decals](#Decals)
	+ [5.12 Collision Volumes](#Collision_Volumes)
	+ [5.13 Selection Volumes](#Selection_Volumes)
	+ [5.14 Attack Behaviours](#Attack_Behaviours)
	+ [5.15 Other](#Other)
* [6 Sub Tables](#Sub_Tables)
	+ [6.1 collisionVolume](#collisionVolume)
	+ [6.2 selectionVolume](#selectionVolume)
	+ [6.3 weapons](#weapons)
	+ [6.4 buildOptions](#buildOptions)
	+ [6.5 SFXTypes](#SFXTypes)
		- [6.5.1 explosionGenerators](#explosionGenerators)
		- [6.5.2 pieceExplosionGenerators](#pieceExplosionGenerators)
	+ [6.6 sounds](#sounds)
		- [6.6.1 sounds Example](#sounds_Example)
		- [6.6.2 sounds Events](#sounds_Events)
	+ [6.7 customParams](#customParams)
* [7 Examples](#Examples)



## Location


UnitDef files are .lua files stored in the `Units/` directory of a Spring Game.



## Purpose


UnitDef files have one purpose; to define the properties of units. 
They are the main description file for what attributes your unit should 
have and how it should behave.



## Source


The engine source code which loads the tags from these files is viewable here:



* [rts/Sim/Units/UnitDef.cpp](https://github.com/spring/spring/blob/106.0/rts/Sim/Units/UnitDef.cpp)


  

The engine source which reads the <#sounds> subtable can be found here:



* [rts/Sim/Units/UnitDefHandler.cpp](https://github.com/spring/spring/blob/106.0/rts/Sim/Units/UnitDefHandler.cpp)


## Data Types


int
An integer number. eg. 5
float
A number with decimals. eg 1.023
bool
A value which can be true or false. eg true
string
Text, or more precisely a string of alphanumeric characters. eg "string of characters"
rgb
Three float components, representing red, green and blue components, ranged from 0.0 to 1.0. eg {0.0, 0.0, 0.0} 
float3
Three float components, eg {0.0, 0.0, 0.0} 
float4
Four float components, eg {0.0, 0.0, 0.0, 0.0} 
## Details


There follows a comprehensive (certain deprecated tags are not 
present) list of the tags available, their data type, default value and a
 brief description of what they do. Bear in mind that the source code 
linked above is the ultimate reference when dealing with these tags. 


In lua tables keys (i.e. the tags) should be lower case, here 
they are represented in camelCase for readability. In your files you may
 use the `lowerkeys` function on your final table to ensure the keys are properly cased.


It is usual to name the returned UnitDef table the internal `unitName` desired for the unit.



### General


string [name](#name)  default: "" lua: humanName 



This is simply the name of the unit as it appears to the player.
string [description](#description)  default: name lua: tooltip 



This is the tooltip description of the unit seen by the player. It defaults to the [name](#name) of the unit.
string [buildPic](#buildPic)  default: "" lua: buildPicName 



The filename of the image to be used as the build picture, assumes `Unitpics/` directory (see [Gamedev:Buildpics](https://springrts.com/wiki/Gamedev:Buildpics "Gamedev:Buildpics")).
string [objectName](#objectName)  default: "" lua: modelname 



The filename of the 3D model file for this unit, assumes `Objects3D/` directory.
string [script](#script)  default: unitName + ".cob" lua: scriptName 



The filename of the animation script file for this unit, assumes `Scripts/` directory. Default assumes .cob file but  [LUS](https://springrts.com/wiki/Animation-LuaScripting "Animation-LuaScripting") should be preferred.
float [maxDamage](#maxDamage)  default: 0.0 lua: health 



The base 'hitpoints' the unit will have.
float [autoHeal](#autoHeal)  default: 0.0 



How much health the unit will regain every second.
float [idleAutoHeal](#idleAutoHeal)  default: 10.0 



How much health the unit will regain every second whilst it is idle.
int [idleTime](#idleTime)  default: 600 



The time in [frames](https://springrts.com/wiki/Frames "Frames") taken until a unit is considered to be idle.
float [buildCostMetal](#buildCostMetal)  default: 1.0 lua: metalCost 



The amount of metal resource the unit costs to build. Cannot be below `1.0`.
float [buildCostEnergy](#buildCostEnergy)  default: 0.0 lua: energyCost 



The amount of energy resource the unit costs to build.
float [buildTime](#buildTime)  default: 0.0 



The time taken to build the unit, in conjunction with the [workerTime](#workerTime) of the constructor. In [Resource Frames](https://springrts.com/wiki/Gamedev:UnitsOfMeasurement#Time "Gamedev:UnitsOfMeasurement"), `Time to build = (buildTime / workerTime)`. Defaults to `0.0` but cannot actually be below `1.0`.
float [mass](#mass)  default: buildCostMetal 



The mass of the unit, used in weapon impulse calculations. Cannot be less than `1.0`.
bool [reclaimable](#reclaimable)  default: true 



Can the unit be reclaimed by a builder?
bool [capturable](#capturable)  default: true 



Can a unit be stolen by a builder using the capture command?
bool [repairable](#repairable)  default: true 



Can the unit be repaired by a builder?
float [maxRepairSpeed](#maxRepairSpeed)  default: 1e20 



The maximum cumulative speed at which this unit type can repair a single target.
string [iconType](#iconType)  default: "default" 



The name of the radar icon type this unit should use (see [Icontypes.lua](https://springrts.com/wiki/Icontypes.lua "Icontypes.lua")).
string [corpse](#corpse)  default: "" lua: wreckName 



The name of the feature this unit should leave behind as a wreck when it dies (see [Gamedev:FeatureDefs](https://springrts.com/wiki/Gamedev:FeatureDefs "Gamedev:FeatureDefs")).
string [explodeAs](#explodeAs)  default: "" 



The name of the weapon this unit should explode as when it is killed (see [Gamedev:WeaponDefs](https://springrts.com/wiki/Gamedev:WeaponDefs "Gamedev:WeaponDefs")).
string [selfDestructAs](#selfDestructAs)  default: "" 



The name of the weapon this unit should explode as when it self destructs (see [Gamedev:WeaponDefs](https://springrts.com/wiki/Gamedev:WeaponDefs "Gamedev:WeaponDefs")). Also used as the [kamikaze](#kamikaze) weapon.
### Resources


float [harvestStorage](#harvestStorage)  default: 0.0 New in version 97.0; ATTENTION: unfinished implementation, can be set in UnitDefs but it can't be read in-game



How much of the metal resource a unit can store when used as an engine-assisted resource 'harvester'. See also [Spring.GetUnitHarvestStorage](https://springrts.com/wiki/Lua_SyncedRead#Unit_Informations "Lua SyncedRead") and [Spring.SetUnitHarvestStorage](https://springrts.com/wiki/Lua_SyncedCtrl#Unit_Resourcing "Lua SyncedCtrl") callouts.
float [metalStorage](#metalStorage)  default: 0.0 



The amount of the metal resource storage the unit contributes.
float [energyStorage](#energyStorage)  default: 0.0 



The amount of the energy resource storage the unit contributes.
float [extractsMetal](#extractsMetal)  default: 0.0 



The amount of the metal resource the unit extracts from the 
ground. The amount extracted depends on the metal map defined in the map
 itself. Works only for structures.
float [windGenerator](#windGenerator)  default: 0.0 



The maximum amount of the energy resource the unit generates 
which is dependant on the map wind. Works only for structures. If wind 
speed is higher than this, the unit will still only produce this much. 
If wind speed is less, it will produce as much as windspeed is.
float [tidalGenerator](#tidalGenerator)  default: 0.0 



The amount of the energy resource the unit generates which is 
dependant on the maps tidal power. Clearly, this only works on water 
structures.
float [metalUse](#metalUse)  default: 0.0 lua: metalUpkeep 



The amount of the metal resource the unit consumes per game 'tick' when activated.
float [energyUse](#energyUse)  default: 0.0 lua: energyUpkeep 



The amount of the energy resource the unit consumes per game 'tick' when activated.
float [metalMake](#metalMake)  default: 0.0 



The amount of the metal resource the unit generates unconditionally per game 'tick'.
float [energyMake](#energyMake)  default: 0.0 



The amount of the energy resource the unit generates unconditionally per game 'tick'.
float [makesMetal](#makesMetal)  default: 0.0 



The amount of the energy resource the unit turns into the metal resource per game 'tick'.
### Sensors


bool [onOffable](#onOffable)  default: false 



Does the unit have an on/off button? Currently the activation 
status tied to this button also turns sensors (other than LOS) on and 
off.
bool [activateWhenBuilt](#activateWhenBuilt)  default: false 



Should the unit's activation status be on or off when it is created?
float [sightDistance](#sightDistance)  default: 0.0 lua: losRadius 



The radius of the units sight (LOS is circular in Spring).
float [airSightDistance](#airSightDistance)  default: 1.5 * sightDistance lua: airLosRadius 



How far away the unit can see aircraft (and some FX).
float [losEmitHeight](#losEmitHeight)  default: 20.0 lua: losHeight New in version 83.0



How high up the unit is the point used to calculate it's LOS vs. the terrain?
float [radarEmitHeight](#radarEmitHeight)  default: 20.0 lua: radarHeight New in version 83.0



How high up the unit is the point used to calculate it's radar vs. the terrain?
int [radarDistance](#radarDistance)  default: 0 lua: radarRadius 



The radius of the units radar.
int [sonarDistance](#sonarDistance)  default: 0 lua: sonarRadius 



The radius of the units sonar.
int [radarDistanceJam](#radarDistanceJam)  default: 0 lua: jammerRadius 



The radius of the units radar jamming.
int [sonarDistanceJam](#sonarDistanceJam)  default: 0 lua: sonarJamRadius 



The radius of the units sonar jamming.
bool [stealth](#stealth)  default: false 



Is the unit undetectable by radar?
bool [sonarStealth](#sonarStealth)  default: false 



Is the unit undetectable by sonar?
int [seismicDistance](#seismicDistance)  default: 0 lua: seismicRadius 



The radius of the unit's seismic (movement) sensor.
float [seismicSignature](#seismicSignature)  default: 0 for units with [floater](#floater), [canHover](#canHover) or [canFly](#canFly), otherwise sqrt(mass / 100.0) 



How fast the seismic ring expands in [elmos](https://springrts.com/wiki/Elmo "Elmo") per frame. Each ping always lasts 15 [frames](https://springrts.com/wiki/Frames "Frames"), so this also determines the maximum radius of the seismic ring.
#### Cloaking


For units with [canCloak](#canCloak) = true:
float [cloakCost](#cloakCost)  default: 0.0 



The energy cost per tick to cloak the unit while it is stationary.
float [cloakCostMoving](#cloakCostMoving)  default: cloakCost 



The energy cost per tick to cloak the unit while it is moving.
bool [initCloaked](#initCloaked)  default: false lua: startCloaked 



Is the unit cloaked as soon as it is created?
float [minCloakDistance](#minCloakDistance)  default: 0.0 



The minimum distance (radius) which the unit must be from any enemy units to remain cloaked.
bool [decloakSpherical](#decloakSpherical)  default: true 



Does [minCloakDistance](#minCloakDistance) apply in 3D or only 2D? i.e. can aircraft flying above the unit decloak it?
bool [decloakOnFire](#decloakOnFire)  default: true 



Does the unit decloak when it fires a weapon?
int [cloakTimeout](#cloakTimeout)  default: 128 



The minimum time, in [frames](https://springrts.com/wiki/Frames "Frames"), between a decloak and subsequent re-cloak.
### Commands


bool [canMove](#canMove)  default: false 



Can the unit be issued Move orders?
bool [canAttack](#canAttack)  default: true 



Can the unit be issued Attack orders?
bool [canFight](#canFight)  default: true 



Can the unit be issued Fight orders?
bool [canPatrol](#canPatrol)  default: true 



Can the unit be issued Patrol orders?
bool [canGuard](#canGuard)  default: true 



Can the unit be issued Guard orders?
bool [canCloak](#canCloak)  default: false 



Can the unit be issued Cloak orders?
bool [canRepeat](#canRepeat)  default: true 



Can the unit be issued Repeat orders?
bool [canSelfDestruct](#canSelfDestruct)  default: true lua: canSelfD 



Can the unit be issued a self destruct order?
int [moveState](#moveState)  default: -1 for mobile units, 1 for structures 



The initial movement state for the unit. Can be -1 - Inherits from factory, 0 - Hold Position, 1 - Manoeuvre or 2 - Roam.
int [fireState](#fireState)  default: -1 for units with [noAutoFire](#noAutoFire) = false, 2 otherwise 



The initial firing state for the unit. Can be -1 - Inherits from factory, 0 - Hold Fire, 1 - Return Fire or 2 - Fire At Will. Since 104.0 there is an additional value 3 - Fire At Neutral.
bool [noAutoFire](#noAutoFire)  default: false lua: canFireControl 



Controls whether or not the unit has a fire state button.
bool [canManualFire](#canManualFire)  default: false 



description = Can the unit be issued ManualFire commands? A ManualFire command will fire any weapons with the [commandfire](https://springrts.com/wiki/Gamedev:WeaponDefs#commandfire "Gamedev:WeaponDefs") tag.
#### Builder Commands


bool [canRestore](#canRestore)  default: builder && [terraformSpeed](#terraformSpeed) > 0 



Can the unit be issued restore terrain commands? For builders only.
bool [canRepair](#canRepair)  default: builder && [repairSpeed](#repairSpeed) > 0 



Can the unit be issued repair commands? For builders only.
bool [canReclaim](#canReclaim)  default: builder && [reclaimSpeed](#reclaimSpeed) > 0 



Can the unit be issued reclaim commands? For builders only.
bool [canResurrect](#canResurrect)  default: builder && [resurrectSpeed](#resurrectSpeed) > 0 



Can the unit be issued resurrection commands? For builders only.
bool [canCapture](#canCapture)  default: builder && [captureSpeed](#captureSpeed) > 0 



Can the unit be issued capture commands? For builders only.
### Builder


bool [builder](#builder)  default: false lua: isBuilder 



Is the unit a builder?
float [buildDistance](#buildDistance)  default: 128.0 



How far away from itself the unit can build, measured to the centre of the unit being built. The minimum value is `38.0`.
bool [buildRange3D](#buildRange3D)  default: false 



Does the builders [buildDistance](#buildDistance) apply in all 3 dimensions or only 2?
float [workerTime](#workerTime)  default: 0.0 lua: buildSpeed 



How fast the builder builds, used in conjunction with the [buildTime](#buildTime) of the unit being built. Effectively, `Time to build = buildTime / workerTime`. If this value is <= `0.0` then [builder](#builder) is set to false.
float [repairSpeed](#repairSpeed)  default: workerTime 



How fast the builder can repair other units.
float [reclaimSpeed](#reclaimSpeed)  default: workerTime 



How fast the builder can reclaim other units and features.
float [resurrectSpeed](#resurrectSpeed)  default: workerTime 



How fast the builder can resurrect corpse features back into living units.
float [captureSpeed](#captureSpeed)  default: workerTime 



How fast the builder can capture other units.
float [terraformSpeed](#terraformSpeed)  default: workerTime 



How fast the builder levels and restores terrain.
bool [canAssist](#canAssist)  default: builder 



Can the builder assist other constructions?
bool [canBeAssisted](#canBeAssisted)  default: true 



Can the builder be assisted by other builders?
bool [canSelfRepair](#canSelfRepair)  default: false 



Can the builder repair itself?
bool [showNanoSpray](#showNanoSpray)  default: true 



Does the builder emit OTA-style nanospray whilst constructing?
float[3] [nanoColor](#nanoColor)  default: {0.2, 0.7, 0.2} aka green 



The RGB colour of a builders' emitted nano particles if [showNanoSpray](#showNanoSpray) = true. Also controls the RBG colour of a unit's own nanoframe if [showNanoFrame](#showNanoFrame) = true.
bool [fullHealthFactory](#fullHealthFactory)  default: ? 



If `true`, units are repaired before they are allowed
 to leave the factory i.e. units from this factory will be healed back 
to 100% health if they are damaged during construction.
bool [isAirbase](#isAirbase)  default: false Removed in 101.0 in favour of more flexible lua custom commands



Is this unit an airbase? Aircraft may land and repair on units which are airbases.
### Movement & Placement


int [footprintX](#footprintX)  default: 1 



How wide the unit is in footprint units, left to right. 1 footprint unit = 16 [elmos](https://springrts.com/wiki/Elmo "Elmo"). Cannot be below `1`. For mobile units this should be the same as the [footprintX](https://springrts.com/wiki/Movedefs.lua#footprintX "Movedefs.lua") of its [movementClass](#movementClass). Also used for obstacle avoidance.
int [footprintZ](#footprintZ)  default: 1 



How wide the unit is in footprint units, top to bottom. 1 footprint unit = 16 [elmos](https://springrts.com/wiki/Elmo "Elmo"). Cannot be below `1`. For mobile units this should be the same as the [footprintZ](https://springrts.com/wiki/Movedefs.lua#footprintZ "Movedefs.lua") of its [movementClass](#movementClass). Also used for obstacle avoidance.
string [yardmap](#yardmap)  default: "" 



Used to determine a structure from a mobile unit. A string of 
characters which defines in detail each 'footprint square' of the 
structure. Each footprint square may be:
`y` - 'Yard' - Always open, unblocking,
`c` - 'Construction' - Open and unblocking only while constructing (for factories, controlled via `COB.YARD_OPEN` see [Animation-LuaCallouts#Other](https://springrts.com/wiki/Animation-LuaCallouts#Other "Animation-LuaCallouts")),
`i` - 'Inversed Construction' - Closed and blocking only while constructing (for factories, controlled via `COB.YARD_OPEN` see [Animation-LuaCallouts#Other](https://springrts.com/wiki/Animation-LuaCallouts#Other "Animation-LuaCallouts")) (New in version 89.0),
`g` - 'Geothermal' - Flags that the unit must be placed over a [geoThermal](https://springrts.com/wiki/Gamedev:FeatureDefs#geoThermal "Gamedev:FeatureDefs") feature, does not actually count as a square,
`h` - 'High Resolution' - Indicates that the yardmap will use double resolution with four times as many characters. Must be the **first** character, and does not count as a square itself (New in version 93.0),
`o` - 'Obstacle' - Always closed, blocking, all other chars are treated the same way.
Tip: 'Draw' out the yardmap over multiple lines. As of 89.0 all whitespace characters are ignored, including newlines.
int [buildingMask](#buildingMask)  default: 1 



[Bitmask](http://en.wikipedia.org/wiki/Mask_(computing))
 representing the types of ground that this structure can be built on. 
Each digit of binary that is set to one means that a ground square with 
the corresponding digit set via [Spring.SetSquareBuildingMask](https://springrts.com/wiki/Lua_SyncedCtrl#Ground "Lua SyncedCtrl") can be built on.
bool [levelGround](#levelGround)  default: false 



For structures. Does the constructor have to level the ground underneath the build area before beginning to build the structure?
string [movementClass](#movementClass)  default: "" lua: moveDef.name 



The name of the movement type a mobile, non aircraft, unit should use. See [Movedefs.lua](https://springrts.com/wiki/Movedefs.lua "Movedefs.lua").
bool [canHover](#canHover)  default: false Removed in 95.0



Is the unit a hovercraft? Hovercraft can cross water of any depth without a speed penalty. Hover's must also have `HOVER` within the name of their [movementClass](#movementClass) (see [Movedefs.lua](https://springrts.com/wiki/Movedefs.lua "Movedefs.lua")).
bool [floater](#floater)  default: false if a [moveClass](#moveClass) is defined, if not true if [waterline](#waterline) = true, false otherwise 



When a mobile unit is crossing water, or a structure is placed 
on water, does it float on top of the water or crawl / lay on the sea 
bed?
bool [upright](#upright)  default: false 



Does the unit follow the terrain or always remain upright? Generally used for walkers.
float [maxSlope](#maxSlope)  default: 0.0 lua: maxHeightDif 



The maximum slope a building can be placed on. Mobile unit's use the [maxSlope](https://springrts.com/wiki/Movedefs.lua#maxSlope "Movedefs.lua") set in their [movementClass](#movementClass). The value is in degrees and is clamped between `0.0` and `89.0`.
 This value is converted to a "maximum allowed height difference" (call 
it M), which involves a hard-coded constant. When a building gets 
placed, the height of each of its footprint squares is compared to a 
reference height (calculated for the build position). If the difference 
exceeds M for any square, that build position is rejected. The value 
readable from lua has been changed from that in the unitdef and reflects
 the internal engine value.
float [minWaterDepth](#minWaterDepth)  default: -10e6 



The minimum depth of water a building can be placed on. Mobile unit's use the [minWaterDepth](https://springrts.com/wiki/Movedefs.lua#minWaterDepth "Movedefs.lua") set in their [movementClass](#movementClass).
float [maxWaterDepth](#maxWaterDepth)  default: 10e6 



The maximum depth of water a building can be placed on. Mobile unit's use the [maxWaterDepth](https://springrts.com/wiki/Movedefs.lua#maxWaterDepth "Movedefs.lua") set in their [movementClass](#movementClass).
float [waterline](#waterline)  default: 0.0 



How low in the water does a ship sit? Higher values means the ship is lower in the water.
float [minCollisionSpeed](#minCollisionSpeed)  default: 1.0 



The minimum net impact speed that will cause a unit to be damaged by collisions with another unit.
bool [pushResistant](#pushResistant)  default: false 



Can the unit be pushed around by other units? Turning it on doesn't remove all pushing but is a marked improvement.
float [maxVelocity](#maxVelocity)  default: 0.0 lua: speed 



The maximum speed attainable by the unit in [elmos](https://springrts.com/wiki/Elmo "Elmo") per frame. If the value is -ve, the absolute value is used.
float [maxReverseVelocity](#maxReverseVelocity)  default: 0.0 lua: rSpeed New in version 99.0



The maximum speed attainable by the unit in reverse in [elmos](https://springrts.com/wiki/Elmo "Elmo") per frame. If the value is -ve, the absolute value is used.
float [acceleration](#acceleration)  default: 0.5 lua: maxAcc 



The acceleration of the unit, in [elmos](https://springrts.com/wiki/Elmo "Elmo") per frame2. If the value is -ve, the absolute value is used.
float [brakeRate](#brakeRate)  default: acceleration lua: maxDec 



The deceleration of the unit, in [elmos](https://springrts.com/wiki/Elmo "Elmo") per frame2. If the value is -ve, the absolute value is used. For units with [canFly](#canFly) = true this is multiplied by `0.1`. Prior to 95.0 this was scaled by 0.1 for aircraft and the default was 3x acceleration.
float [myGravity](#myGravity)  default: 0.4 



As Spring aircraft are slower than real aircraft this tag allows
 to lower gravity to compensate. Multiplies against map gravity for 
aircraft, replaces map gravity for ground vehicles if non-zero.
float [turnRate](#turnRate)  default: 0.0 



How fast the unit can turn. `degrees per seconds = 0.16 * turnRate`.
bool [turnInPlace](#turnInPlace)  default: true 



Does the unit turn on the spot (like a person or tank) or must it be moving forwards to turn (like a car).
float [turnInPlaceSpeedLimit](#turnInPlaceSpeedLimit)  default: A complex formula based on [turnRate](#turnRate) and [maxVelocity](#maxVelocity) 



For units with [turnInPlace](#turnInPlace) = false,
 this defines the minimum speed it will slow down to (the speed at which
 the turn is actually performed can be higher depending on the angular 
difference and [turnRate](#turnRate)).
float [turnInPlaceAngleLimit](#turnInPlaceAngleLimit)  default: 0.0 New in version 86.0



For units with [turnInPlace](#turnInPlace) = true, defines the maximum angle (in degrees) of a turn above which it starts to brake.
bool [blocking](#blocking)  default: true 



Does the unit block the movement of other units? (Mines, i.e. non-mobile units with the [kamikaze](#kamikaze) tag default to `false`).
float [crushResistance](#crushResistance)  default: mass New in version 85.0



How resistant is the unit to being crushed? Any [**MoveClass**](https://springrts.com/wiki/Movedefs.lua "Movedefs.lua") with a [crushStrength](https://springrts.com/wiki/Movedefs.lua#crushStrength "Movedefs.lua") greater than this will crush the unit - IFF this has been enabled via [Spring.SetUnitBlocking](https://springrts.com/wiki/Lua_SyncedCtrl#Unit_Control "Lua SyncedCtrl") and the collider impulse exceeds that of the colidee.
### Flanking


int [flankingBonusMode](#flankingBonusMode)  default: flankingBonus.defaultMode set in [Modrules.lua](https://springrts.com/wiki/Modrules.lua "Modrules.lua") 



The mode of operation of Spring's inbuilt flanking system. Can be `0` - No flanking bonus. Mode `1` builds up the ability to move over time, and swings to face attacks, but does not respect the way the unit is facing. Mode `2` also can swing, but moves with the unit as it turns. Mode `3` stays with the unit as it turns and otherwise doesn't move, the ideal mode to simulate something such as tank armour.
float[3] [flankingBonusDir](#flankingBonusDir)  default: {0.0, 0.0, 1.0} 



This is the direction vector where the armour is facing; i.e. 
where the least damage is applied. The default is straight forwards.
float [flankingBonusMax](#flankingBonusMax)  default: 1.9 



The maximum multiplier to the damage dealt, when a unit is hit from the opposite direction to [flankingBonusDir](#flankingBonusDir).
float [flankingBonusMin](#flankingBonusMin)  default: 0.9 



The minimum multiplier to the damage dealt, when a unit is hit from the same direction as [flankingBonusDir](#flankingBonusDir).
float [flankingBonusMobilityAdd](#flankingBonusMobilityAdd)  default: 0.01 



This defines the ability of [flankingBonusDir](#flankingBonusDir) to move over time. Its value is added to the mobility every [SlowUpdate](https://springrts.com/wiki/SlowUpdate "SlowUpdate"). When the unit is attacked, the build up mobility value is multiplied by a vector facing the attack, which is added to [flankingBonusDir](#flankingBonusDir).
### Aircraft


bool [canFly](#canFly)  default: false 



Can the unit fly, i.e. is it an aircraft?
bool [canSubmerge](#canSubmerge)  default: false 



Can the aircraft land underwater?
bool [factoryHeadingTakeoff](#factoryHeadingTakeoff)  default: true 



Controls the take-off behaviour of aircraft with [hoverAttack](#hoverAttack) = true. `true` means planes start matching their heading right after taking off from the pad, `false` means they maintain the heading of the pad until reaching [cruiseAlt](#cruiseAlt).
bool [collide](#collide)  default: true 



Does the unit collide with other aircraft, or can it occupy the same space?
bool [hoverAttack](#hoverAttack)  default: false 



Controls whether the aircraft flys and attacks like a fighter/bomber or a helicopter/gunship.
bool [airStrafe](#airStrafe)  default: true 



For aircraft with [hoverAttack](#hoverAttack) = true, controls if the unit strafes side to side while attacking or remains stationary.
float [cruiseAlt](#cruiseAlt)  default: 0.0 lua: wantedHeight 



The altitude in [elmos](https://springrts.com/wiki/Elmo "Elmo") which the unit attempts to fly at while cruising.
float [airHoverFactor](#airHoverFactor)  default: -1.0 lua: dlHoverFactor 



For aircraft with [hoverAttack](#hoverAttack) = true, less then `0` means it can land and >= `0` indicates how much the unit will move during hovering on the spot.
bool [bankingAllowed](#bankingAllowed)  default: true 



For aircraft with [hoverAttack](#hoverAttack) = true, controls whether or not the unit banks when moving turning.
bool [useSmoothMesh](#useSmoothMesh)  default: true 



Does the aircraft follow the real map terrain or the special 
smoothed out navigation mesh generated by Spring specifically for 
aircraft?} Can become problematic for construction aircrafts, building 
in canyons.
float [maxFuel](#maxFuel)  default: 0.0 Removed in 101.0 in favour of more flexible lua custom commands



The maximum flight time in seconds before aircraft must return to an airbase to refuel.
float [refuelTime](#refuelTime)  default: 5.0 Removed in 101.0 in favour of more flexible lua custom commands



The time in seconds required to refuel the aircraft at an airbase.
float [minAirbasePower](#minAirbasePower)  default: 0.0 Removed in 101.0 in favour of more flexible lua custom commands



The minimum [workerTime](#workerTime) an airbase must have to repair / refuel this aircraft.
bool [canLoopbackAttack](#canLoopbackAttack)  default: false 



Can the aircraft perform an [Immelmann turn](http://en.wikipedia.org/wiki/Immelmann_turn)?
#### Advanced Air Tags


The following set of tags are not well understood and using non-default values can lead to undesired flight behaviours.  
  

float [wingDrag](#wingDrag)  default: 0.07 



The drag caused by the aircraft's wing. Clamped between `0.0` and `1.0`.
float [wingAngle](#wingAngle)  default: 0.08 



The angle between the front and the wing plane.
float [frontToSpeed](#frontToSpeed)  default: 0.1 



How far nose can be unaligned to speed vector before accelleration is applied.
float [speedToFront](#speedToFront)  default: 0.07 



Rate for the nose to align to new (true) direction change. Values above 0.1 may lead to cumulative speedup issues.
float [crashDrag](#crashDrag)  default: 0.005 



The drag used when crashing. Clamped between `0.0` and `1.0`.
float [maxBank](#maxBank)  default: 0.8 



The maximum roll (z-axis rotation) the aircraft can achieve.
float [maxPitch](#maxPitch)  default: 0.45 



The maximum pitch (x-axis rotation) the aircraft tries to keep.
float [turnRadius](#turnRadius)  default: 500.0 



Hint to Spring unit AI about the required turning radius.
float [verticalSpeed](#verticalSpeed)  default: 3.0 



The speed of takeoff and landing, at least for gunships ([hoverAttack](#hoverAttack) = true).
float [maxAileron](#maxAileron)  default: 0.015 



The maximum turn speed around the roll (z) axis.
float [maxElevator](#maxElevator)  default: 0.01 



The maximum turn speed around the pitch (x) axis.
float [maxRudder](#maxRudder)  default: 0.004 



The maximum turn speed around the yaw (y) axis.
float [maxAcc](#maxAcc)  default: 0.065 



The maximum acceleration or 'engine power' of the aircraft.
float [attackSafetyDistance](#attackSafetyDistance)  default: 0 Exists only in version 99.0



Fighters abort dive toward target if within attackSafetyDistance
 and try to climb back to normal altitude while still moving toward 
target. It's disabled by default. Set to half of the minimum weapon 
range to avoid collisions, enemy fire, AOE damage. If set to greater 
than the weapon range, the unit will fly over the target like a bomber. 
This tag was removed in version 100.0 and changed to a [Spring.SetMoveTypeData](https://springrts.com/wiki/Lua_MoveCtrl#MoveType-Controlling "Lua MoveCtrl") key.
#### Flares


The following set of tags are rarely used and are hardcoded to only work vs. missile weapons. The texture is hardcoded to be `flareprojectiletexture` defined in [Resources.lua](https://springrts.com/wiki/Resources.lua "Resources.lua").  
  

bool [canDropFlare](#canDropFlare)  default: false 



Can this aircraft drop flares to distract missile weapons?
float [flareReload](#flareReload)  default: 5.0 lua: flareReloadTime 



The time in seconds between successive flare drops.
float [flareDelay](#flareDelay)  default: 0.3 



The delay between detecting an incoming missile and launching flares. Multiplied by a random number between 1 and 16.
float [flareEfficiency](#flareEfficiency)  default: 0.5 



The probability that an incoming missile will target the flare instead of the aircraft.
float[3] [flareDropVector](#flareDropVector)  default: {0.0, 0.0, 0.0} 



The direction vector which flares are emitted in.
int [flareTime](#flareTime)  default: 3 



The lifetime of a dropped flare in [frames](https://springrts.com/wiki/Frames "Frames").
int [flareSalvoSize](#flareSalvoSize)  default: 4 



How many flares are dropped at once?
int [flareSalvoDelay](#flareSalvoDelay)  default: 0 



The delay in [frames](https://springrts.com/wiki/Frames "Frames") between the release of each individual flare in a burst.
### Transports


int [transportSize](#transportSize)  default: 0 



The size of units that the transport can pick up, in terms of the passengers [footprintX](#footprintX).
int [minTransportSize](#minTransportSize)  default: 0 



The smallest size of unit that the transport can pick up, in terms of the passengers [footprintX](#footprintX).
int [transportCapacity](#transportCapacity)  default: 0 



The total number of units that the transport can pick up, with each unit multiplied by it's [footprintX](#footprintX)
 size. Prior to 101.0 if this tag is not present, then any 
Script.AttachUnit and Script.DropUnit call in the animation script will 
be ignored (See [Animation-LuaCallouts#Other](https://springrts.com/wiki/Animation-LuaCallouts#Other "Animation-LuaCallouts")), in successive versions all units can use [Spring.UnitAttach](https://springrts.com/wiki/Lua_SyncedCtrl#Unit_Control "Lua SyncedCtrl") et al regardless of this tag.
float [transportMass](#transportMass)  default: 100000.0 



The total cumulative [mass](#mass) of passengers the transport can carry.
float [minTransportMass](#minTransportMass)  default: 0.0 



The minimum [mass](#mass) passenger the transport can carry.
float [loadingRadius](#loadingRadius)  default: 220.0 



How far away in [elmos](https://springrts.com/wiki/Elmo "Elmo") can the transporter pick up and drop units?
float [unloadSpread](#unloadSpread)  default: 5.0 



How spread out the passengers are when unloaded. Is multiplied by the passengers radius.
bool [isFirePlatform](#isFirePlatform)  default: false 



Can transported units still aim and shoot while loaded by this transport?
bool [holdSteady](#holdSteady)  default: false 



If `true` - passengers are slaved to orientation of transporter attachment piece, if `false` - passengers are slaved to orientation of transporter body.
bool [releaseHeld](#releaseHeld)  default: false 



Does the transporter unload it's passengers when it dies?
bool [cantBeTransported](#cantBeTransported)  default: false for mobile units, true for structures 



Controls if a unit is transportable at all or not. If `false` it is overridden by [Modrules.lua](https://springrts.com/wiki/Modrules.lua "Modrules.lua") `transportability` subtable tags.
bool [transportByEnemy](#transportByEnemy)  default: true 



Controls if a unit can be transported by an enemy transport. i.e. can it be kidnapped.
int [transportUnloadMethod](#transportUnloadMethod)  default: 0 



For air transports. Can be `0` - Land to unload individually, `1` - Flyover drop (i.e. Parachute), or `2` - Land and flood unload all passengers. Can be used on ground transports with mixed results.
float [fallSpeed](#fallSpeed)  default: 0.2 



For air transports with [transportUnloadMethod](#transportUnloadMethod) = 1. The speed in [elmos](https://springrts.com/wiki/Elmo "Elmo") per second which units will fall at when released from the transport.
float [unitFallSpeed](#unitFallSpeed)  default: 0.0 



Allows you to override [fallSpeed](#fallSpeed) for an individual passenger.
### Categories


string [category](#category)  default: "" 



The category tag is a string of separate words, each 
representing a category of units. There is a maximum of 32 categories. 
The primary purpose of categories is weapon targeting (See <#weapons>). Be aware that if no category is set, by default the unit will not be targetable due to [onlyTargetCategory](#onlyTargetCategory) defaulting to a null string also.
string [noChaseCategory](#noChaseCategory)  default: "" 



The unit will still target enemies with a matching [category](#category), but will not chase after it if it moves out of weapon range.
### Decals


bool [leaveTracks](#leaveTracks)  default: false 



Does the unit leave a track mark decal behind it when it moves? For mobile units.
string [trackType](#trackType)  default: "stdTank" 



The filename of the image, without extension, assumed to be in `Bitmaps/Tracks/`,
 to be used as the track decal. The red channel of the image controls 
the brightness and the green channel the alpha (how visible it is) of 
the track. Blue channel is unused.
float [trackWidth](#trackWidth)  default: 32.0 



The width of the track decal left on the ground, in [elmos](https://springrts.com/wiki/Elmo "Elmo").
float [trackOffset](#trackOffset)  default: 0.0 



How far back in [elmos](https://springrts.com/wiki/Elmo "Elmo") the track should be drawn from the centre of the unit.
float [trackStrength](#trackStrength)  default: 32.0 



How visible or 'deep' the track mark should be. Also used to determine how long the decal should last.
float [trackStretch](#trackStretch)  default: 1.0 



How much the track is stretched in the forward direction compared to the sides (i.e. used to change aspect ratio).
bool [useBuildingGroundDecal](#useBuildingGroundDecal)  default: false 



For structures, do they display a ground decal on the terrain under their model?
string [buildingGroundDecalType](#buildingGroundDecalType)  default: "" 



The filename of the image to be used as ground decal. Assumed to be in `Unittextures/`.
int [buildingGroundDecalSizeX](#buildingGroundDecalSizeX)  default: 4 



How wide the decal is left to right, in footprint units.
int [buildingGroundDecalSizeY](#buildingGroundDecalSizeY)  default: 4 



How wide the decal is top to bottom, in footprint units.
float [buildingGroundDecalDecaySpeed](#buildingGroundDecalDecaySpeed)  default: 0.1 



A measure of how quickly the decal should fade out if the 
structure dies. Essentially this value is multiplied by the time since 
death and subtracted from the original alpha until the decal is fully 
transparent.
### Collision Volumes


For a deeper explanation of these tags, see [Gamedev:CollisionVolumes](https://springrts.com/wiki/Gamedev:CollisionVolumes "Gamedev:CollisionVolumes"). Note that all collision checks first do a pre-check with the unit *radius* before doing the colvol checks. Ergo the unit *radius* must be larger or equal to the colvol!


  

bool [usePieceCollisionVolumes](#usePieceCollisionVolumes)  default: false lua: collisionVolume.defaultToPieceTree 



When turned on the model and UnitDef collision volumes are 
ignored and Spring generates a bounding box volume for each piece of the
 unit model. These volumes can be manipulated or replaced by  [Spring.SetUnitPieceCollisionVolumeData](https://springrts.com/wiki/Lua_SyncedCtrl#Unit_Control "Lua SyncedCtrl"). Increases the performance cost of collision calculations.
bool [useFootPrintCollisionVolume](#useFootPrintCollisionVolume)  default: false lua: .collisionVolume.defaultToFootprint New in version 92.0



Replaces any defined collision volume with a box with dimensions
 equal to the object's footprint (this also overrides any custom scaling
 and/or offsets).
  

The following three tags can instead be replaced with a <#collisionVolume> subtable:


string [collisionVolumeType](#collisionVolumeType)  default: "s" lua: collisionVolume.type 



What shape should the unit's collision volume be? Can be "box", "sphere or a cylinder aligned to an axis; "cylX", "cylY", "cylZ".
float[3] [collisionVolumeScales](#collisionVolumeScales)  default: {0.0, 0.0, 0.0} lua: collisionVolume.scale{X|Y|Z} 



The lengths of the collision volume in each of the three axes. 
Note that non-spherical ellipsoids and elliptical cylinders are not 
supported.
float[3] [collisionVolumeOffsets](#collisionVolumeOffsets)  default: {0.0, 0.0, 0.0} lua: collisionVolume.offset{X|Y|Z} 



The offset from the unit centre to the hit volume centre in each axis.
  

The following tags have now been removed from the engine:


int [collisionVolumeTest](#collisionVolumeTest)  default: 0 Removed in 90.0 (Now always continuous)



The type of test used to detect collisions. Can be `0` (discrete) or `1`
 (continuous). Use the latter for catching high speed projectiles which 
may otherwise 'skip through' small collision volumes, but beware of the 
increased performance cost.
float[3] [modelCenterOffset](#modelCenterOffset)  default: {0.0, 0.0, 0.0} Removed in 89.0 (Now set via lua)



How far from the model's defined centre should the centre of the unit be?
### Selection Volumes


Introduced in 104.0, units may now have custom selection volumes in 
exactly the same way as collision volumes were already defined.


  

bool [usePieceSelectionVolumes](#usePieceSelectionVolumes)  default: false lua: .selectionVolume.defaultToPieceTree New in version 104.0



When turned on the model and UnitDef selection volumes are 
ignored and Spring generates a bounding box volume for each piece of the
 unit model (the same volumes are used for collision and selection). 
These volumes can be manipulated or replaced by  [Spring.SetUnitPieceColisionVolumeData](https://springrts.com/wiki/Lua_SyncedCtrl#Unit_Control "Lua SyncedCtrl"). Increases the performance cost of selection calculations.
bool [useFootPrintSelectionVolume](#useFootPrintSelectionVolume)  default: false lua: .selectionVolume.defaultToFootprint New in version 104.0



Replaces any defined selection volume with a box with dimensions
 equal to the object's footprint (this also overrides any custom scaling
 and/or offsets).
  

The following three tags can instead be replaced with a <#selectionVolume> subtable:


string [selectionVolumeType](#selectionVolumeType)  default: "s" lua: collisionVolume.type New in version 104.0



What shape should the unit's selection volume be? Can be "box", "sphere or a cylinder aligned to an axis; "cylX", "cylY", "cylZ".
float[3] [selectionVolumeScales](#selectionVolumeScales)  default: {0.0, 0.0, 0.0} lua: .selectionVolume.scale{X|Y|Z} New in version 104.0



The lengths of the selection volume in each of the three axes. 
Note that non-spherical ellipsoids and elliptical cylinders are not 
supported.
float[3] [selectionVolumeOffsets](#selectionVolumeOffsets)  default: {0.0, 0.0, 0.0} lua: .selectionVolume.offset{X|Y|Z} New in version 104.0



The offset from the unit centre to the selection volume centre in each axis.
### Attack Behaviours


int [highTrajectory](#highTrajectory)  default: 0 lua: highTrajectoryType 



Can the unit fire it's (ballistic) weapons in a high trajectory arc? Can be `0` - Low trajectory only, `1` - High trajectory only, or `2` - Toggle button.
bool [kamikaze](#kamikaze)  default: false lua: canKamikaze 



Does the unit attack its target by blowing itself up?
float [kamikazeDistance](#kamikazeDistance)  default: 0.0 lua: kamikazeDist 



How close to the target, in [elmos](https://springrts.com/wiki/Elmo "Elmo"), the unit must get before detonating. Measured in 3D, not 2D.
bool [kamikazeUseLOS](#kamikazeUseLOS)  default: false 



Does the target unit have to be in LOS when detonating or only within [kamikazeDistance](#kamikazeDistance).
bool [strafeToAttack](#strafeToAttack)  default: false 



Should the unit move sideways when it can't shoot?
### Other


string [decoyFor](#decoyFor)  default: "" 



The UnitDef name (not human [name](#name)) which this unit is a decoy for.
int [selfDestructCountdown](#selfDestructCountdown)  default: 5 lua: selfDCountdown 



The length in seconds taken between issuing self destruct order and the unit exploding.
float [damageModifier](#damageModifier)  default: 1.0 lua: armoredMultiple 



The multiplier applied to weapon damage when the units ARMORED status (See [Lua\_ConstCOB](https://springrts.com/wiki/Lua_ConstCOB "Lua ConstCOB")) is turned on.
bool [isTargetingUpgrade](#isTargetingUpgrade)  default: false lua: targFac 



Does the unit upgrade the targeting so that units shoot accurately at enemy units which are in radar but not in LOS.
bool [isFeature](#isFeature)  default: false 



Does the unit immediately die into it's [corpse](#corpse) feature when built? Used mainly for making walls.
bool [hideDamage](#hideDamage)  default: false 



Should the units current health be invisible to enemy players?
bool [showPlayerName](#showPlayerName)  default: false 



Should the unit display it's controlling player as its name instead of [name](#name). Generally used for commander or hero units.
bool [showNanoFrame](#showNanoFrame)  default: true 



Does the unit show an OTA-style nanoframe whilst being constructed?
int [unitRestricted](#unitRestricted)  default: MAX\_UNITS lua: maxThisUnit 



How many of this unit type may a player control at once? 
Defaults to being the maximum amount of units controllable. Is 
overridden by lobby unit restrictions.
float [power](#power)  default: [buildCostMetal](#buildCostMetal) + ([buildCostEnergy](#buildCostEnergy) / 60.0) 



The relative power of the unit. Used in weapon targeting priority and experience gain calculations.
## Sub Tables


### collisionVolume


The `collisionVolume` subtable of a UnitDef replaces the older individual [collisionVolumeType](#collisionVolumeType), [collisionVolumeScales](#collisionVolumeScales) and [collisionVolumeOffsets](#collisionVolumeOffsets) tags.


string [type](#type)  default: "s" lua: .collisionVolume.type 



What shape should the unit's collision volume be? Can be "box", "sphere" or a "cylinder".
string [axis](#axis)  default: "z" 



Which axis does the unit's collision volume lie along? Can be "x", "y" or "z".
float[3] [scales](#scales)  default: {0.0, 0.0, 0.0} lua: .collisionVolume.scale{X|Y|Z} 



The lengths of the collision volume in each of the three axes. 
Note that non-spherical ellipsoids and elliptical cylinders are not 
supported.
float[3] [offsets](#offsets)  default: {0.0, 0.0, 0.0} lua: .collisionVolume.offset{X|Y|Z} 



The offset from the unit centre to the hit volume centre in each axis.
### selectionVolume


The `selectionVolume` subtable of a UnitDef can replace the individual [selectionVolumeType](#selectionVolumeType), [selectionVolumeScales](#selectionVolumeScales) and [selectionVolumeOffsets](#selectionVolumeOffsets) tags.


string [type](#type)  default: "s" lua: .selectionVolume.type 



What shape should the unit's selection volume be? Can be "box", "sphere" or a "cylinder".
string [axis](#axis)  default: "z" 



Which axis does the unit's selection volume lie along? Can be "x", "y" or "z".
float[3] [scales](#scales)  default: {0.0, 0.0, 0.0} lua: .selectionVolume.scale{X|Y|Z} 



The lengths of the selection volume in each of the three axes. 
Note that non-spherical ellipsoids and elliptical cylinders are not 
supported.
float[3] [offsets](#offsets)  default: {0.0, 0.0, 0.0} lua: .selectionVolume.offset{X|Y|Z} 



The offset from the unit centre to the selection volume centre in each axis.
### weapons


The `weapons` subtable of a UnitDef tells Spring which weapons the unit has. It is a simple array (number indexed table) of `weaponName`s (not the human readable `name`!).


The following additional tags are associated with this subtable:


string [name](#name)  default: "" 



The `weaponName` of the weapon (See [Gamedev:WeaponDefs](https://springrts.com/wiki/Gamedev:WeaponDefs "Gamedev:WeaponDefs")). If using the [weapondefs\_post.lua](https://springrts.com/mediawiki/index.php?title=Weapondefs_post.lua&action=edit&redlink=1 "Weapondefs post.lua (page does not exist)") provided by [springcontent.sdz](https://springrts.com/wiki/Springcontent.sdz "Springcontent.sdz"), you may include the WeaponDef tables within the UnitDef as the `weaponDefs` subtable, and refer to them with `def` rather than `name`. This can be a useful way to organise definitions if units do not generally share weapons.
string [badTargetCategory](#badTargetCategory)  default: "" 



A string of unit [category](#category) entries which this weapon prefers to avoid targeting. i.e. given two units which *can* be targeted, any unit whose [category](#category) matches any entry in this tag, will be targeted last. (See <#Categories>)
string [onlyTargetCategory](#onlyTargetCategory)  default: "" 



A string of unit [category](#category) entries which this weapon can target. i.e. any unit whose [category](#category) does not match any entry in this tag, cannot be targeted by this weapon. (See <#Categories>)
int [slaveTo](#slaveTo)  default: 0 



The number of the weapon which this weapon is slaved to. A 
slaved weapon can only target what it's master is targeting. Weapon 
numbers start at `1` and correspond to the index of the weapon within the subtable.
float[3] [mainDir](#mainDir)  default: {0.0, 0.0, 1.0} i.e. forwards 



A vector representing the firing direction of this weapon if it has a limited firing arc. Used in conjunction with [maxAngleDif](#maxAngleDif) (See [Gamedev:WeaponMainDir](https://springrts.com/wiki/Gamedev:WeaponMainDir "Gamedev:WeaponMainDir")).
float [maxAngleDif](#maxAngleDif)  default: 360.0 



How wide this weapons limited firing arc is in degrees. Symmetrical about [mainDir](#mainDir) i.e. `180.0` is 90 degree freedom either way (See [Gamedev:WeaponMainDir](https://springrts.com/wiki/Gamedev:WeaponMainDir "Gamedev:WeaponMainDir")).
float [fuelUsage](#fuelUsage)  default: 0.0 



How much fuel in seconds is deducted from the units initial [maxFuel](#maxFuel) when this weapon fires.
### buildOptions


The `buildOptions` subtable of a UnitDef tells Spring 
which other units the unit can build (in the case of a builder) or 
produce (in the case of a factory).
It is a simple array (number indexed table) of `unitName`s (not the human readable [name](#name)!).


There are no additional tags specific to this subtable.



### SFXTypes


The `SFXTypes` subtable of a UnitDef tells Spring which [CEG](https://springrts.com/wiki/CEG "CEG") effects are associated with the unit. It consists of two further subtables, with no additional tags specific to them.



#### explosionGenerators


The `explosionGenerators` subtable of `SFXTypes` tells Spring which [CEGs](https://springrts.com/wiki/CEG "CEG") the unit's script can call, via the `EmitSFX()` callout (See [Animation-LuaCallouts#Effects](https://springrts.com/wiki/Animation-LuaCallouts#Effects "Animation-LuaCallouts")). It is a simple array (number indexed table) of CEG names, prefaced by the string `"custom:"`. 



#### pieceExplosionGenerators


New in version 83.0


The `pieceExplosionGenerators` subtable of `SFXTypes` tells Spring which [CEGs](https://springrts.com/wiki/CEG "CEG") the unit's script can pick at random to attach to a flying unit piece, created from the `Explode()` callout (See [Animation-LuaCallouts#Effects](https://springrts.com/wiki/Animation-LuaCallouts#Effects "Animation-LuaCallouts")). It is a simple array (number indexed table) of CEG names, with no prefix.


Forum thread (with examples): [pieceExplosionGenerators](http://springrts.com/phpbb/viewtopic.php?t&t=27554)



### sounds


The `sounds` subtable of a UnitDef tells Spring which sound files to play when the unit triggers various events.


Files are assumed to be in the `Sounds/` directory; accepted formats are .wav and .ogg, the former being assumed if no extension is given.


Sounds can be defined in one of three ways:



1. Each event can be used as though it were a `string` tag referring to the filename.
2. Each event can be the name of a subtable, which is a simple array 
containing the filenames. One sound is picked at random from the list 
each time the event occurs.
3. Each event can be the name of a subtable, which is a simple array containing further tables, which contain the following tags:


string [file](#file)  default: "" 



The filename of the sound to play.
float [volume](#volume)  default: 1.0 



The default volume of the sound.
Spring checks any referenced sound filename to see if a SoundItem has
 been created, which allows greater control over how it is played (See [Sounds.lua](https://springrts.com/wiki/Sounds.lua "Sounds.lua")).



#### sounds Example


For clarification, here is an example of all three methods:



````
sounds = {
  -- Method 1
  ok = 'oksound', -- .wav appended
  -- Method 2
  arrived = {
    'arrived1.wav',
    'arrived2.wav',
  },
  -- Method 3
  select = {
    { file = 'selsound1.ogg', volume = 2.0 },
    { file = 'selsound2.ogg', volume = 2.5 },
  },
}
````
#### sounds Events


The events called by the engine are as follows:



* **`ok`**


Unit is issued a command.
* **`select`**


Unit is selected by the player.
* **`arrived`**


Unit has arrived at its destination. Mobile ground units only.
* **`build`**


Unit begins building. Called for both factories and mobile construction units.
* **`activate`**


Unit is activated, i.e. Is turned on. Also called when a mobile ground unit starts moving.
* **`deactivate`**


Unit deactivates, i.e. Is turned off.
* **`cant`**


Unit cannot carry out this order. Loaded but not currently called by the engine.
* **`underattack`**


Unit gets attacked. Loaded but not currently called by the engine.
### customParams


The `customParams` subtable of a UnitDef allows the game 
designer to give their units custom attributes, which can then be 
accessed via lua gadgets and widgets. It is a map (key-value pair 
indexed table) of strings. When accessing these attributes in lua the 
strings can be turned back into numbers, bools or even tables. This 
gives great control to game designers to essentially implement their own
 behaviour tags.


There are no additional tags specific to this subtable



## Examples


MC:L implements OO with inheritance (base classes in [unitdefs\_pre.lua](http://sourceforge.net/p/mwspring/code/HEAD/tree/Gamedata/unitdefs_pre.lua#l36))


  

['Balanced Annihilation' UnitDefs](http://imolarpg.dyndns.org/trac/balatest/browser/trunk/units/)


['Conflict Terra' UnitDefs](http://code.google.com/p/conflictterra/source/browse/#svn/games/CT/units/)


['Evolution RTS' UnitDefs](https://github.com/EvolutionRTS/Evolution-RTS/tree/master/units/)


['Imperial Winter' UnitDefs](https://github.com/imperialwinter/swiw.sdd/tree/master/units/)


['Journeywar' UnitDefs](http://code.google.com/p/journeywar/source/browse/#svn/trunk/units/)


['MechCommander: Legacy' UnitDefs](http://sourceforge.net/p/mwspring/code/HEAD/tree/units/)


['Spring: 1944' UnitDefs](https://github.com/spring1944/spring1944/tree/master/units/)


['Spring Tutorial Game' UnitDefs](http://code.google.com/p/springtutorialgame/source/browse/#svn/trunk/SpringTutorialGame.sdd/units/)


['XTA' UnitDefs](http://code.google.com/p/xta-springrts/source/browse/#svn/trunk/units/)


['ZeroK' UnitDefs](https://github.com/ZeroK-RTS/Zero-K/tree/master/units/)







Retrieved from "<https://springrts.com/mediawiki/index.php?title=Gamedev:UnitDefs&oldid=31904>"
[Category](https://springrts.com/wiki/Special:Categories "Special:Categories"): * [Game Dev](https://springrts.com/wiki/Category:Game_Dev "Category:Game Dev")
