* [help](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/General-Commands#help)
* [clh](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/General-Commands#clh)
* [cls](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/General-Commands#cls)
* [clear-history](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/General-Commands#clear-history)
* [clear-screen](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/General-Commands#clear-screen)
* [config](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/General-Commands#config)
* [goto](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/General-Commands#goto)
* [reload](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/General-Commands#reload)
* [set-module](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/General-Commands#set-module)

### help 
Retrieves the list of available commands  
  
![Prompt Help](http://clintpatterson.com/Portals/1/Images/Prompt-Gifs/Promp-Help.gif?ver=2017-02-15-223447-830)
***
### clh
Shortcut for clear-history
***
### cls
Shortcut for clear-screen
***
### clear-history
Empties the list of Prompt commands you have previously executed in your current session
***
### clear-screen
Clears the Prompt console window, giving you a blank screen
***
### config
Configures the Prompt console  
  
  
_**Parameter**_  
--height  
  
* height: 
 * **Type:** CSS Unit Expression
 * **Required**: No
 * **Description:** Specifies the height of the Prompt console in CSS units (200px, 50%, 30pt, etc.). If you only pass one argument to the config command, Prompt will assume that argument is the height. In that case you do not need to explicitly use --height

Example usage: _config 50%_
  

***
### goto
Navigates the browser to the specified page
  
_**Parameter**_  
--id  
  
* id 
 * **Type:** Integer
 * **Required**: Yes
 * **Description:** Specify the Page (Tab) ID of the page to which you want to navigate. Explicit use of the --id flag is not needed. Simply pass in the Page ID as the first argument after the command name

Example usage: _goto 74_
    

***
### reload
Causes the browser to reload the page
***
### set-mode
Sets the DNN view mode. For example: Edit mode vs. Layout mode.
  
_**Parameter**_  
--mode  
  
* mode
 * **Type:** DNN View Mode
 * **Required**: Yes
 * **Description:** One of three view modes: edit, layout, or view. You do not need to specify the --mode flag explicitly. Simply type one of the view mode values after the command.

Example usage: _set-mode view_
