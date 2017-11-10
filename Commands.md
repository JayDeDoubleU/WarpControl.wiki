The basic commands for WarpControl are as follows:
* **[/warp](#warp-command)**
* **[/setwarp](#setwarp-command)**
* **[/delwarp](#delwarp-command)**
* **[/warps](#warps-command)**
* **[/wcreload](#wcreload-command)**

***


### Warp Command
This command is used in this form: **/warp WARPNAME**
* This command will teleport the player to the selected warp form WARPNAME.
* The permission to use this is **wc.warp**

***

### Setwarp Command
This command is used in this form: **/setwarp WARPNAME**
* This command will set a warp at the location of the player running the command.
* The permission to use this is **wc.setwarp**

* In addition to the above permission, the player must have the permission to the determine the amount of warps they can set. This is done by using the groups that you set in the config.yml. If you have a group named 'Member: 3' in the config.yml, you would give the player 'wc.sethome.Member', this will allow the player to set 3 wraps.

***

### Delwarp Command
This command is used in this form: **/delwarp WARPNAME**
* This command will delete the warp that the player uses in the command.
* The permission to use this is **wc.delwarp**
* Also the permission of 'wc.delwarp.unlimited' is available.

***

### Warps Command
This command is used in this form: **/warps**
* This command will show a list of all warps.
* The permission to use this is **hx.setwarp**

Also this command can be used with additional arguments:
* Use of **/warp -s** will show the player only the warps that they set.
* Use of **/warp -o PLAYERNAME** will show the player only the warps of the player they used in the command. 

***

### Wcreload Command

The usage of this command is: **/wcreload**
* This command reloads the config.yml and messages.yml file.
* The permission to use this is **wc.reload**