* [get-page](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Page-Commands#copy-module)
* [list-pages](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Page-Commands#delete-module)
* [new-page](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Page-Commands#list-modules)
* [set-page](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Page-Commands#move-module)
* [delete-page](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Page-Commands#delete-page)
* [restore-page](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Page-Commands#restore-page)
* [purge-page](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Page-Commands#purge-page)

### get-page 
Retrieves details about the specified page  
  
  _**Parameters**_  
--name  
--id  
--parentid  
  
* name 
 * **Type:** String
 * **Description:** The name (not title) of the page.  
  
* id 
 * **Type:** Integer
 * **Required**: Yes
 * **Description:** Explicitly specifies the Page ID to retrieve. Use of the flag is not required. You can simply provide the ID value as the first argument.
  
* parentid 
 * **Type:** Integer
 * **Required**: Yes
 * **Description:** The Page/Tab ID of the page's parent in the page hierarchy  

 Example usages:  
* _"get-page"_ - Gets info on the current paged
* _"get-page 72"_ - Gets info on the page with pageid 72
* _"get-page --name "Home""_ - Gets info on the page with the name "Home"  
* _"get-page --name "Page 1a" --parentid 72"_ - Gets info on the page named "Page 1a" who has a parent page with the id of 72
  
***
### list-pages
Retrieves a list of pages based on the specified criteria
***
### new-page
Creates a new page within the portal based on specified criteria
***
### set-page
Sets or updates properties of the specified page
***
### delete-page
Sends a page to the DNN Recycle Bin
***
### restore-page
Recovers a page from the DNN Recycle Bin
***
### purge-page
Permanently deletes a page from the DNN Recycle Bin