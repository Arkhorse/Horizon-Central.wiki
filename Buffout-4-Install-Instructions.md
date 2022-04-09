# Prerequisites

* [F4SE](http://f4se.silverlock.org)
* [Address Library for F4SE Plugins](https://www.nexusmods.com/fallout4/mods/47327)
* [xSE PluginPreloader F4](https://www.nexusmods.com/fallout4/mods/33946)
* [Buffout 4](https://www.nexusmods.com/fallout4/mods/47359)
    * TBB Redistributables (Part of the Main Files Section)
* [Microsoft Visual C++ Redistributable](https://docs.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170)

# Install Instructions

## Download F4SE and manually install:
* `f4se_1_10_163.dll`
* `f4se_steam_loader.dll`
* `f4se_loader.exe`
* `Data`

To the games root folder
The Fallout 4 Root folder is often:
* `Steam\steamapps\common\Fallout 4`
* `SteamLibrary\steamapps\common\Fallout 4`<br>

Basically where the games exe file is at.

## Download Address Library for F4SE Plugins and manually install it.
This goes into `~\Fallout 4\Data\`.
You can install it with your Mod Manager. However it is usually recommended to manually install pure F4SE mods like this.

## xSE PluginPreloader F4 and manually install it.
This goes into the games Root folder.
### Mod Organizer 2 Users:
You will need to go into <code>xSE PluginPreloader.xml</code> and change <br>
`<LoadMethod Name="ImportAddressHook">` to<br>
`<LoadMethod Name="OnThreadAttach">`<br>

## Buffout 4 and manually install it.
The Buffout 4 zip goes into `~\Fallout 4\Data\`.<br>
The TBB Redistributables goes into the games Root folder.

## Microsoft Visual C++ Redistributable
This is required to make parts of Buffout 4 work. Download and install both the `x86` and the `x64` versions.<br>

# Logs
Once this is done any crash logs will be found in `%User%\Documents\My Games\Fallout4\F4SE\`.
They will be named like this:<br>
* `crash-2021-09-05-23-26-00.log`<br>
* `crash-%datestamp%.log`<br>

# Checks
If you want to quickly see if this is working, check the buffout4.log in `%User%\Documents\My Games\Fallout4\F4SE\`.<br>
There should be quite a bit of data in there. If there is nothing, the log doesnt exist, or there is only a few lines, then you did something wrong.

## File List
### F4SE
* <code>~\Fallout 4\f4se_1_10_163.dll</code>
* <code>~\Fallout 4\f4se_steam_loader.dll</code>
* <code>~\Fallout 4\f4se_loader.exe</code>
* <code>~\Fallout 4\Data\Scripts\ *.pex</code>
* <code>~\Fallout 4\Data\Scripts\Source\User\ *.psc</code>
### Buffout 4
* <code>~\Fallout 4\tbbmalloc.dll</code>
* <code>~\Fallout 4\F4SE\Plugins\Buffout4.dll</code>
* <code>~\Fallout 4\F4SE\Plugins\Buffout4.toml</code>
* <code>~\Fallout 4\F4SE\Plugins\Buffout4_preload.txt</code>
### xSE PluginPreloader F4
* <code>~\Fallout 4\xSE PluginPreloader.xml</code>
* <code>~\Fallout 4\IpHlpAPI.dll</code>
###  Address Library for F4SE Plugins
* <code>~\Fallout 4\F4SE\Plugins\version-1-10-163-0.bin</code>

# Incompatible Mods
These mods are not compatible with Buffout 4 for various reasons
## Bakka Scrapheap
Buffout 4's memory allocation system actually replaces the memory allocators rather than just increasing the limit. So there is no reason to use Bakka with Buffout 4.


