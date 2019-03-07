# Introduction

In this section, the structure of LaSuli web extension will be documented and explained. LaSuli was developed according to the Mozilla Browser Extension standard. The complete documentation for Mozilla Browser Extensions can be found [here](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions).

# Structure 

A web extension is essentially a collection of files that are packaged for easy distribution and installation. The files and directories usually follow a certain structure, which components will be described below.

## manifest.json

This is the only file that is mandatory for every extension. In this file, the basic metadata of the extension will be described.

In LaSuli's project, this file can be found in the **extension** directory. The following metadata is described in the manifest.json file of LaSuli's project:
* Name
* Description
* Version
* Manifest version
* Permissions

The manifest.json file can also contain pointers to several other types of files. In the case of LaSuli:
* Applications
* Default settings for both browser and sidebar (title, icons, etc)
* Background scripts

## Background Scripts

Web extensions often need to perform long-term operations, that should not depend on the particular web page or browser window. To help with that, we have background scripts. They are loaded as soon as the web extension is opened and will stay until the extension is disabled/uninstalled. It is also possible to load background pages by specifying a HTML-file. The script has to be specified in the manifest.json file (as mentioned above).

In LaSuli, the background scripts can be found in **src/backgroundScripts** directory. 

The specification in the manifest.json file is done in the following manner:
![Background script specification in manifest.json file](https://pasteboard.co/I4jxuuO.png)