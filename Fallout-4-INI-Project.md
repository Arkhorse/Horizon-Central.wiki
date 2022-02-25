# This page is dedicated to my INI project
All content is in `Fallout4Custom.ini` unless otherwise stated

## INI Syntax
INI syntax requires that everything be in "blocks". These are named using square brackets (`[]`). The INI's are sorted so the Booleans (`b`) are first, then Floats (`f`), Integers (`i`), Strings (`s`) then something that uses `u`. I dont know what `u` is.
## INI
```ini
[Archive]
bInvalidateOlderFiles=1
sResourceDataDirsFinal=

[Display]
bComputeShaderDeferredTiledLighting=0
bPrecipitationOcclusion=1
bSinglePassDirShadow=1
fBlendSplitDirShadow=96.0000
fDirShadowDistance=8000.0000
iPresentInterval=0
sAntiAliasing=FXAA
uPipboyTargetHeight=1400
uPipboyTargetWidth=1752

[General]
bPreloadLinkedAreas=1
iTextureDegradeDistance0=5000
iTextureDegradeDistance1=7500
iTextureUpgradeDistance0=5000
iTextureUpgradeDistance1=7500

[Gameplay]
fPlayerDisableSprintingLoadingCellDistance=0

[Grass]
bAllowCreateGrass=1
bAllowLoadGrass=0
bDrawShaderGrass=1
fGrassFadeRange=3750
iMaxGrassTypesPerTexure=3
iMinGrassSize=35

[Interface]
bAutoSizeQuickContainer=1
iHUDColorB=255 # White HUD
iHUDColorG=255 # White HUD
iHUDColorR=255 # White HUD

[Launcher]
bEnableFileSelection=1 # Unknown if this is actually required

[LOD]
bUseTextureUpgrade=1

[NVFlex]
# Entirely disables this, but you still need the Weapon Debris Fix
bNVFlexDrawDebris=0
bNVFlexEnable=0
bNVFlexInstanceDebris=0
fKillRadius0=2000.0000
fKillRadius1=3000.0000
fKillRadius2=4000.0000
iMaxNeighbors0=32
iMaxNeighbors1=48
iMaxNeighbors2=64
iMaxParticles0=6000
iMaxParticles1=16000
iMaxParticles2=32768
iQuality=0

[Papyrus]
# Default settings. These should not be changed, except the log related ones
bEnableLogging=0
bEnableProfiling=0
bEnableTrace=0
bLoadDebugInformation=0
fExtraTaskletBudgetMS=1.2
fPostLoadUpdateTimeMS=500.0
fUpdateBudgetMS=1.2
iMaxAllocatedMemoryBytes=76800
iMaxMemoryPageSize=512
iMinMemoryPageSize=128

[TerrainManager]
bKeepLowDetailTerrain=0
```