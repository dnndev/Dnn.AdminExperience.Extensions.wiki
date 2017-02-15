* [get-user](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/User-Commands#get-user)
* [list-users](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/User-Commands#list-users)
* [new-user](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/User-Commands#new-user)
* [delete-user](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/User-Commands#delete-user)
* [purge-user](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/User-Commands#purge-user)
* [restore-user](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/User-Commands#restore-user)
* [add-roles](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/User-Commands#add-roles)
* [reset-password](https://github.com/dnndev/Dnn.AdminExperience.Extensions/wiki/User-Commands#reset-password)

### get-user 
Retrieves details about the specified user
***
### list-users
Retrieves a list of users based on the specified criteria
***
## new-user
  
_**Parameters**_  
--email  
--username  
--displayname  
--firstname  
--lastname  
--password  
--approved  
--notify
  
* email 
 * **Type:** String
 * **Required:** Yes
 * **Description:** The user's Email address.
  
* username  
 * **Type:** String
 * **Required:** Yes
 * **Description:** The user's Username.
  
* displayname 
 * **Type:** String
 * **Required:** No
 * **Description:** The display name for the user. If not specified the Display name will be the user's _firstname_ + _single space_ + _lastname_.  
  
* firstname 
 * **Type:** String
 * **Required:** Yes
 * **Description:** The user's first name.
  
* lastname
 * **Type:** String
 * **Required:** Yes
 * **Description:** The user's last name.
  
* password 
 * **Type:** String
 * **Required:** No
 * **Default:** Auto-generated
 * **Description:** The Password for the user account. If not specified, a random password will be generated. Note that unless you are forcing the user to reset their password, you should ensure that someone is notified of the password.
  
* approved
 * **Type:** Boolean
 * **Required:** No
 * **Default:** True
 * **Description:** Whether the user account is authorized.
  
* notify
 * **Type:** Boolean
 * **Required:** No
 * **Default:** False
 * **Description:** If true, the system email will be sent to the user at the user's email address. The type of email is determined by the registration type. If this is not passed, the default portal settings will be observed. If the site's registration mode is set to None, no email will be sent regardless of the value of --notify.
  
 Example usage: _"new-user --username "edoorne" --email "edoorne@myemail.com --firstname "Erik" --lastname "van Doorne""_
   
  
***
### delete-user
Deletes the specified user, but the user can still be recovered as it has not yet been "purged" (a soft delete)
***
### purge-user
Permanently deletes the user that has previously been marked as "deleted" (a hard delete)
***
### restore-user
Recovers a user that is marked as "deleted" (soft-deleted) but has not yet been purged
***
### add-roles
Add one or more DNN Security Roles to a user
***
### reset-password
Sends a reset password email to the user