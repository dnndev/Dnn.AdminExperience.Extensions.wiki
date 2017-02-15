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