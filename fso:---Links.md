All fso:// links share the same basic structure:
fso://\<action>/\<param 1>/\<param 2>/...

## Implemented actions

* __focus__  
  Focus the mod manager's window.
* __run__/<__mod id__>  
  This launches a mod. If the mod isn't installed, the mod manager will ask the user if they want to install the mod. If the user agrees, the mod is launched as soon as the installation finishes. If the given mod is not found, the mod manager will display an error message.
* __install__/<__mod id__>  
  Tells the mod manager to install a mod. The user has to allow the installation.
* __settings__/<__mod id__?>  
  If a mod id is given, the specified mod's settings are opened. Otherwise FSO's settings are shown.

## Drafted (not yet implemented)

* __add_repo__/<__repo url__>/<__repo name__?>  
  Add a new repository to the mod manager's repo list. The URL has to be urlencoded. The name is optional.


## Knossos specific

* __mode__/<__traditional__ | __nebula__>  
  This changes Knossos' UI mode.