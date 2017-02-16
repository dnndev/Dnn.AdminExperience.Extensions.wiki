* [clear-cache](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Host-Commands#clear-cache)
* [get-host](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Host-Commands#get-host)
* [new-extension](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Host-Commands#new-extension)
* [restart-application](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Host-Commands#restart-application)

### clear-cache 
Clears the server cache & reloads the page
***
### get-host
Retrieves information about the DNN installation  
  
![DNN Prompt Get-Host Command](http://clintpatterson.com/Portals/1/Images/Prompt-Gifs/Get-Host.gif?ver=2017-02-15-224534-133)
***
### new-extension
Installs an extension in the DNN instance
  
_**Parameter**_  
--path  
  
* path: 
 * **Type:** String
 * **Required**: Yes
 * **Description:** A valid path to the installable file on the webserver

Example usage: _new-extension "/DesktopModules/MyModule/Install/Install.aspx"_
***
### restart-application
Restarts the DNN instance