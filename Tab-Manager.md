## Description
This extension adds the ability to manage tabs and windows in QupZilla.
## Prerequisites
The TabManager-extension has to be activated as described in the chapter `General Configuration` on the extensions [homepage](https://github.com/QupZilla/qupzilla-plugins/wiki).
## Configuration
You will have to choose between two configuration options:

(1) SideBar: Will display the TabManager in the sidebar like the history or the bookmarks.<br>
(2) Window: Will open the TabManager in a separate window. This mode is intended to use for managing a lot of windows or tabs.

![tbm1](http://i.imgur.com/uvVqEAi.png)<br>
*Image 1: Configuration options*
## Usage
This image shows the TabManager in the sidebar-mode:

![tbm2](http://i.imgur.com/KmOKs0k.png)<br>
*Image 2: TabManager in the Sidebar-Mode*

With the TabManager you will be able to group the tabs by

- Window
- Domain
- Host

and to perform actions like

- Detach checked tabs
- Bookmark checked tabs
- Close checked tabs

![tbm3](http://i.imgur.com/Gh8bEXo.png)<br>
*Image 3: TabManager in action*

The TabManager is a powerful extension to manage tabs and/ or windows.
## Known Issues

* SideBySide doesn't use the last activated window, because MainApplication::getWindow() doesn't return it.<br>
* Group By Domain doesn't support multi-part TLDs.<br>
* TabManager doesn't detect changing in pinned tabs, because there is not a related signal in QupZilla code.

## TODOs

* Using a more accurate domain name detection, please see [public suffix list](http://mxr.mozilla.org/mozilla-central/source/netwerk/dns/effective_tld_names.dat?raw=1).<br>
* Modifying `refresh` algorithm for updating changed items and not all items.<br>
* Fixing `Known Issues`