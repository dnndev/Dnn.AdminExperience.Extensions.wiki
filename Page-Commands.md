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
   
_**Parameters**_  
--deleted  
--visible  
--partentid    
--name  
--title  
--skin  
--path  
  
* deleted 
 * **Type:** Boolean
 * **Required**: No
 * **Description:** If true, only pages that have been deleted (i.e. in DNN's Recycle Bin) will be returned. If false then only pages that have not been deleted will be returned. If the flag is specified but has no value, then true is assumed. If the flag is not specified, both deleted and non-deleted pages will be returned.

* visible 
 * **Type:** Boolean
 * **Required**: No
 * **Description:** If true, only pages that are visible in the navigation menu will be returned. If false then only pages that hidden will be returned. If the flag is specified but has no value, then true is assumed. If the flag is not specified, both visible and hidden pages will be returned.

* parentid 
 * **Type:** Integer
 * **Required**: No
 * **Description:** The Page ID (Tab ID) of the parent page whose child pages you'd like to retrieve. If the first argument is a valid Page ID, you do not need to explicitly use the --parentid flag

* name 
 * **Type:** String
 * **Required**: No
 * **Description:** Retrieve only pages whose name matches the expression. Can use the asterisk wildcard (*) to match 0 or more characters.

* title 
 * **Type:** String
 * **Required**: No
 * **Description:** Retrieve only pages whose title matches the expression. Can use the asterisk wildcard (*) to match 0 or more characters.

* skin  
 * **Type:** String
 * **Required**: No
 * **Description:** Retrieve only pages whose skin matches the expression. Can use the asterisk wildcard (*) to match 0 or more characters.

* path  
 * **Type:** String
 * **Required**: No
 * **Description:** Retrieve only pages whose path matches the expression. Can use the asterisk wildcard (*) to match 0 or more characters.
  
 Example usages:  
* _"list-pages"_ - Lists all pages in current portal  
* _"list-pages 43"_ - Lists info on the page with pageid of 43  
* _"list-pages --parentid 43"_ - Lists info about child pages of a parent page with the id of 43  
* _"list-pages --deleted"_ - Lists all pages in the Recycle Bin
* _"list-pages --path //Admin//*Management*"_ - Lists all "Management" pages in the Admin menu  
  
  

***
### new-page
Creates a new page within the portal based on specified criteria  
  
_**Parameters**_  
--name  
--title  
--url    
--parentid  
--description  
--keywords  
--visible  
  
* name 
 * **Type:** String
 * **Required**: Yes
 * **Description:** The name to use for the page. The --name flag does not have to be explicitly declared if the first argument is a string and not a flag.  
  
* title 
 * **Type:** String
 * **Required**: No
 * **Description:** The display title for the page.  
  
* url 
 * **Type:** String
 * **Required**: No
 * **Description:** A custom URL to use for the page. If not specified, the --name is used by DNN when creating the URL 

* parentid 
 * **Type:** Integer
 * **Required**: No
 * **Description:** If you want this to be the child of a page, specify that page's ID as the --parentid
  
* description 
 * **Type:** String
 * **Required**: No
 * **Description:** The description to use for the page.  
  
* keywords 
 * **Type:** String
 * **Required**: No
 * **Description:** Keywords to use for the page.  

* visible  
 * **Type:** Boolean
 * **Required**: No
 * **Description:** If true, the page will be visible in the site's navigation menu.  
  
Example usage(s):
* _"new-page "My New Page"_ - Creates a new page named "My New Page" by implicitly using the --name parameter. 
* _"new-page --name "My New Page" --title "Prompt's Page Title" --keywords "Prompt, DNN, DotNetNuke"_ - Creates a new paged named "My New Page" with keywords "Prompt, DNN, & DotNetNuke"    
  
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