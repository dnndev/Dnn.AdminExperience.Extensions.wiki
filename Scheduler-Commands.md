* get-task
* list-tasks
* set-task

### get-task
Retrieves details for the specified DNN Schedule item  
  
_**Parameters**_  
--id  
  
* id 
 * **Type:** Integer
 * **Required**: Yes
 * **Description:** The Schedule ID for the item you want to retrieve. If you pass the ID as the first value after the command name, you do not need to explicitly use the --id flag name.

 Example usage: _"get-task 11"_ - Gets info about the task with task id 11.
   

***
### list-tasks
Retrieves a list of schedule items based on the specified criteria  
  
![DNN Prompt List-Tasks Command](http://clintpatterson.com/Portals/1/Images/Prompt-Gifs/List-Tasks.gif?ver=2017-02-15-230302-403)  

***
### set-task
Sets or updates properties of the specified schedule task  
  
  
_**Parameters**_  
--id  
--enabled  
  
* id 
 * **Type:** Integer
 * **Required**: Yes
 * **Description:** The Schedule ID of the task you want to update. You can avoid explicitly typing the --id flag by just passing the Schedule ID as the first argument. 
  
* enabled 
 * **Type:** Boolean
 * **Required**: No
 * **Description:** When true, the specified task will be enabled. When false, the specified task will be disabled.

 Example usage: _"set-task 3 --enabled false"_ - Sets the task with the id of 3 to being disabled.