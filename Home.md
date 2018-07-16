# <img src="https://github.com/PresentKim/MakePluginPlus-PMMP/blob/master/assets/icon/index.svg" height="50" width="50"> MakePluginPlus  
__A plugin for [PMMP](https://pmmp.io) :: Make plugin with more option__  
  
[![license](https://img.shields.io/github/license/PresentKim/MakePluginPlus-PMMP.svg?label=License)](./LICENSE)
[![release](https://img.shields.io/github/release/PresentKim/MakePluginPlus-PMMP.svg?label=Release)](../../releases/latest)
[![download](https://img.shields.io/github/downloads/PresentKim/MakePluginPlus-PMMP/total.svg?label=Download)](../../releases/latest)

## What is this?   
Make plugin plus is plugin that build phar file of source plugin like `DevTools:makeplugin`.  
And support more build option than `DevTools:makeplugin`.  
  
  
## Features  
- [x] Add more option on make plugin  
  - [x] Option of code  
    - [x] Code optimize  
    - [x] Rename local variable to shortest  
    - [x] Remove comments  
    - [x] Remove whitespaces  
  - [x] Option of build file (.phar file)  
    - [x] Skip metadata  
    - [x] Skip stub  
    - [x] Include minimal files  
      - `plugin.yml`
      - `src/`
      - `resources/`
    - [x] Compress build file  
    - [x] Configure the build file name  
- [x] Support configurable things  
  
  
## Configurable things  
- [x] Configure the build file name  
  - [x] in `lang/eng.ini` file  
- [x] Configure the language for messages  
  - [x] in `lang/eng.ini` file  
- [x] Configure the command (include subcommands)  
  - [x] in `lang/eng.ini` file  
- [x] Configure the make plugin option
  - [x] in `config.yml` file  
  
The configuration files is created when the plugin is enabled.  
The configuration files is loaded  when the plugin is enabled.  
  
  
## Command  
Main command : `/makepluginplus <plugin name>`  
  - Type `*` in `<plugin name>`, build all folder plugins 
  
  
## Permission  
| permission         | default | description  |  
| ------------------ | ------- | ------------ |  
| makepluginplus.cmd | OP      | main command |  
  
  
## Require plugin  
[**DevTools**](https://github.com/pmmp/PocketMine-DevTools)  