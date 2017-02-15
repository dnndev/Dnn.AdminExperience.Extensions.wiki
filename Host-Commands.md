* [clear-cache](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Host-Commands#clear-cache)
* [get-host](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Host-Commands#get-host)
* [new-extension](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Host-Commands#new-extension)
* [restart-application](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Host-Commands#restart-application)

### clear-cache 
Clears the server cache & reloads the page
***
### get-host
Retrieves information about the DNN installation
***
### new-extension
Installs an extension in the DNN instance
  
_**Parameter**_  
--path  
  
* path: 
 * **Type:** String
 * **Required**: Yes
 * **Description:** A valid path to the installable file on the webserver

Example usage: _new-extension --path "/DesktopModules/MyModule/Install/Install.aspx"_
***
### restart-application
Restarts the DNN instance