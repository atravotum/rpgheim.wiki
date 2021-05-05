# Welcome to the rpgheim wiki!

## If you've already done modding with Jotunn before you can just use this, otherwise use the [full tutorial](https://github.com/atravotum/rpgheim/wiki/Jotunn-ReadMe-Setup-Instructions).

* To get started clone the repo.

###  Once you have it you'll need to do a few things before hand. 

* First one is to create a new file called **Enviornment.props** in the root of the rpgheim, where the .sln exists.
Add the following into **Enviornment.props** file you just created. - Change the path to yours, as it says.
--- Ugly.. sorry.
> 
`<?xml version="1.0" encoding="utf-8"?>`
`<Project ToolsVersion="Current" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">`
  `<PropertyGroup>`
    `<!-- Needs to be your path to the base Valheim folder -->`
    `<VALHEIM_INSTALL>I:\SteamLibrary\steamapps\common\Valheim</VALHEIM_INSTALL>`
  `</PropertyGroup>`
`</Project>`
> 
***

* Then open the project, it will look broken, no problem. Right-Click on RPGHeim Project, click Properties.
* Change the output path to inside to point to your Valhiem Bepinex folder in the following format: I:\SteamLibrary\steamapps\common\Valheim\BepInEx\plugins\RPGHeim\

* Build and you should be good to go.

