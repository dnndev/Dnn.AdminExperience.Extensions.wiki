* [get-page](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Page-Commands#copy-module)
* [list-pages](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Page-Commands#delete-module)
* [new-page](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Page-Commands#list-modules)
* [set-page](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Page-Commands#move-module)
* [delete-page](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Page-Commands#delete-page)
* [restore-page](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Page-Commands#restore-page)
* [purge-page](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/Page-Commands#purge-page)

***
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
* _"get-page"_ - Gets info on the current page
* _"get-page 72"_ - Gets info on the page with pageid 72
* _"get-page --name "Home""_ - Gets info on the page with the name "Home"  
* _"get-page --name "Page 1a" --parentid 72"_ - Gets info on the page named "Page 1a" who has a parent page with the id of 72
  
***
### list-pages
Retrieves a list of pages based on the specified criteria  
  
![DNN Prompt List-Pages Command](http://clintpatterson.com/Portals/1/Images/Prompt-Gifs/List-pages.gif?ver=2017-02-15-225724-077)
   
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
* _"new-page --name "My New Page" --title "Prompt's Page Title" --keywords "Prompt, DNN, DotNetNuke"_ - Creates a new page named "My New Page" with keywords "Prompt, DNN, & DotNetNuke"    
  
***
### set-page
Sets or updates properties of the specified page  
  
  _**Parameters**_  
--id  
--name  
--title  
--url  
--parentid  
--description  
--keywords  
--visible  
  
* id 
 * **Type:** Integer
 * **Required:** No  
 * **Default:** Current Page Id
 * **Description:** The ID of the page you want to update. If not specified, the command will operate on the current page.  

* name 
 * **Type:** String  
 * **Required:** No  
 * **Description:** The name to use for the page.  
  
* title 
 * **Type:** String  
 * **Required:** No  
 * **Description:** The display title for the page.  
  
* url 
 * **Type:** String  
 * **Required:** No 
 * **Description:** A custom URL to use for the page. If not specified, the --name is used by DNN when creating the URL
  
* parentid 
 * **Type:** String  
 * **Required:** No 
 * **Description:** If you want this to be the child of a page, specify that page's ID as the --parentid
  
* description 
 * **Type:** String  
 * **Required:** No 
 * **Description:** The description to use for the page 
  
* keywords 
 * **Type:** String  
 * **Required:** No 
 * **Description:** Keywords to use for the page
  
* visible 
 * **Type:** Boolean  
 * **Required:** No 
 * **Description:** If true, the page will be visible in the site's navigation menu 

Example usage(s):
* _"set-page --title "My New Page Title" --name LandingPage1"_ - Updates properties on current page  
* _"set-page --id 72 --parentid 79"_ - Changes the parent of a page    
  
***
### delete-page
Sends a page to the DNN Recycle Bin  
  
_**Parameters**_  
--id  
--parentid  
  
* id 
 * **Type:** Integer
 * **Required:** Yes
 * **Description:** Explicitly specifies the Page ID to delete. Use of the flag name is not required. You can simply provide the ID value as the first argument. Required if --parentid is not specified.
  
* parentid
 * **Type:** Integer
 * **Required:** See Description
 * **Description:** When you want to delete all child pages of a certain page, use this flag and specify the parent's Page ID. Required if --id is not specified.

 Example usage(s): 
* _"delete-page 987"_ - Deletes page with the page id of 987
* _"delete-page --parentid 987"_ - Deletes all first-level of children of the page with pageid 987. 

## Note: At this time, Prompt will not allow you to delete any pages that have children.
   
  
***
### restore-page
Recovers a page from the DNN Recycle Bin  
  
  _**Parameters**_  
--id  
--name  
--parentid  
  
* id 
 * **Type:** String
 * **Required:** See notes  
 * **Description:** Explicitly specifies the Page ID to delete. Use of the flag name is not required. You can simply provide the ID value as the first argument. Required if --parentid and --name are not specified.
  
* name 
 * **Type:** String
 * **Required:** See notes  
 * **Description:** Specifies the name (not title) of the page that should be restored. This can be combined with --parentid to target a page name with a specific Parent page. Required if --parentid and --name are not specified.
  
* parentid 
 * **Type:** String
 * **Required:** See notes  
 * **Description:** When you want to restore all child pages of a certain page, use this flag and specify the parent's Page ID. Required if --id and --name are not specified. 
    
 Example usage(s):
*_"restore-page 999"_ - Restores the page with pageid 999  
*_"restore-page --name "Page1""_ - Restores the page with the name of "Page1"
*_"restore-page --parentid 999"_ - Restores all pages with the common parent page that has the pageid of 999

***
### purge-page
Permanently deletes a page from the DNN Recycle Bin  
  
  _**Parameters**_  
--id  
--name  
--parentid  
  
* id 
 * **Type:** String
 * **Required:** See notes  
 * **Description:** Explicitly specifies the Page ID to delete. Use of the flag name is not required. You can simply provide the ID value as the first argument. Required if --parentid and --name are not specified.
  
* name 
 * **Type:** String
 * **Required:** See notes  
 * **Description:** Specifies the name (not title) of the page that should be restored. This can be combined with --parentid to target a page name with a specific Parent page. Required if --parentid and --name are not specified.
  
* parentid 
 * **Type:** String
 * **Required:** See notes  
 * **Description:** When you want to restore all child pages of a certain page, use this flag and specify the parent's Page ID. Required if --id and --name are not specified. 
    
Example usage(s):  
*_"purge-page 999"_ - Permanently removes the page with pageid 999  
*_"purge-page --name "Page1""_ - Permanently removes the page with the name of "Page1"
*_"purge-page --parentid 999"_ - Permanently removes all pages with the common parent page that has the pageid of 999
  
  