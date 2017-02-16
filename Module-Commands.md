  
* [copy-module](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Module-Commands#copy-module)
* [delete-module](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Module-Commands#delete-module)
* [list-modules](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Module-Commands#list-modules)
* [move-module](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Module-Commands#move-module)
* [get-module](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Module-Commands#get-module)
* [restore-module](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Module-Commands#restore-module)

  

***

### copy-module 
Copies a module to the specified page  
  
_**Parameters**_  
--id  
--pageid  
--topageid  
--includesettings
  
* id 
 * **Type:** Integer
 * **Required**: Yes
 * **Description:** Explicitly specifies the Module ID of the module to copy. Use of the flag is not required. You can simply provide the ID value as the first argument.

    
* pageid 
 * **Type:** Integer
 * **Required**: Yes
 * **Description:** The Page ID of the page that contains the module you want to copy.
  
  
* topageid 
 * **Type:** Integer
 * **Required**: Yes
 * **Description:** The Page ID of the target page. The page to which you want to copy the module.
  
  
* includesettings 
 * **Type:** Boolean
 * **Required**: No
 * **Description:** If true, Prompt will copy the source module's settings to the copied module.

Example usage: _"copy-module 358 --pageid 71 --topageid 75"_
  
***
### delete-module
Permanently deletes the module instance and all referenced instances, or soft-deletes a module on a specific page. This does not uninstall modules or affect module definitions.
  
_**Parameters**_  
--id  
--pageid  
  
* id 
 * **Type:** Integer
 * **Required**: Yes
 * **Description:** Explicitly specifies the Module ID of the module to retrieve. Use of the flag is not required. You can simply provide the ID value as the first argument.
  
* pageid 
 * **Type:** Integer
 * **Required**: No
 * **Description:** Specifies the Page ID of the page on which the module to delete resides. When you specify the pageid in addition to the required id, the module will be sent to the DNN Recycle Bin as opposed to being permanently deleted.
  
Example usage: _"delete-module 345"_  

***
### list-modules
Retrieves a list of modules based on the specified criteria  
  
![DNN Prompt List-Modules Command](http://clintpatterson.com/Portals/1/Images/Prompt-Gifs/List-Modules.gif?ver=2017-02-15-225416-830)
  
_**Parameters**_  
--name  
--title  
--all  
--deleted    
  
* name 
 * **Type:** String
 * **Required**: No
 * **Description:** The name of the module to search for. This accepts the wildcard (*) character to do partial searches. The Module Name is not the same thing as the module's Friendly Name or the module's Title. To find the Module Name, list-modules on a page containing the module. Searches are case-insensitive.
    
* title 
 * **Type:** String
 * **Required**: No
 * **Description:** The title of the module to search for. This accepts wildcard (*) placeholders representing 0 or more characters. Searches are case-insensitive.
  
* all 
 * **Type:** Boolean
 * **Required**: No
 * **Description:** When specified, the command will operate on all modules for the current portal. This flag does not need a value.  
  
* deleted 
 * **Type:** Boolean
 * **Required**: No
 * **Description:** When specified, the command will find all module instances in the portal that are in the Recycle Bin (if --deleted is true), or all module instances not in the Recycle Bin (if operate --deleted is false). If the flag is specified but no value is given, it will default to true. This flag may be used with --name and --title to further refine the results.  
  
Example usages:  
* _"list-modules"_ - Lists modules on current page
* _"list-modules 72"_ - Lists modules on the page with pageid 72
* _"list-modules --all"_ - Lists all modules in current portal
* _"list-modules --all --name XMod*"_ - Lists modules filtered by name. In this case XMod & XMod Pro modules will be returned
* _"list-modules 72 --name XMod"_ - Lists modules on a specific page filtered by module name. In this case all XMod & XMod Pro modules on the page with pageid 72 will be returned  
* _"list-modules --all --title Configure* --name Site*"_ - Lists all modules filtered on name & title. In this case all modules in the portal whose module name starts with site and title starts with configure.

***
### move-module
Moves a module to the specified page  
  
_**Parameters**_  
--id  
--pageid  
--topageid  
  
* id 
 * **Type:** Integer
 * **Required**: Yes
 * **Description:** Explicitly specifies the Module ID of the module to copy. Use of the flag is not required. You can simply provide the ID value as the first argument. 
  
* pageid 
 * **Type:** Integer
 * **Required**: Yes
 * **Description:** The Page ID of the page that contains the module you want to copy. 
  
* topageid 
 * **Type:** Integer
 * **Required**: Yes
 * **Description:** The Page ID of the target page. The page to which you want to copy the module.  
  
Example usage: _"move-moduel 358 --pageid 71 --topageid 75"_  
  
***
### get-module
Retrieves details about a single module  
  
_**Parameters**_  
--id  
  
* id 
 * **Type:** Integer
 * **Required**: Yes
 * **Description:** Explicitly specifies the Module ID of the module to copy. Use of the flag is not required. You can simply provide the ID value as the first argument. 
  
Example usage: _"get-module 359"_    
  
***
### restore-module
Recovers a module from the DNN Recycle Bin  
  
_**Parameters**_  
--id 
--pageid 
  
* id 
 * **Type:** Integer
 * **Required**: Yes
 * **Description:** Explicitly specifies the Module ID of the module to retrieve. Use of the flag is not required. You can simply provide the ID value as the first argument.
  
* pageid 
 * **Type:** Integer
 * **Required**: Yes
 * **Description:** The Page ID of the page on which the module you want to restore resided prior to deletion.

  
Example usage: _"restore-module 359 --pageid 71"_     
  