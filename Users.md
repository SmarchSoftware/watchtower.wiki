* [User Matrix](#user-matrix)
* [User Role Sync](#user-role-sync)

> :hand: **Note** About the Users Admin Pages
> ***
> For convenience (mostly during development) there is a small users admin section provided with Watchtower. While **it does allow you** to create, edit, delete, synchronize users it only allows you to do so with the **name, email (and when necessary "password") fields** from the users table in the database.

>As your app grows and takes shape you will probably have your own users page later with many more fields to manage. At that point you can change the :scroll: [Watchtower Dashboard Configuration Options](https://github.com/SmarchSoftware/watchtower/wiki/Configuration-Options) to point the link to your own users admin pages. However you are not required to do so, you can modify the views provided with Watchtower if you prefer to continue using the views provided.

## User Matrix
The user matrix is the most useful of the user pages provided with Watchtower. It allows you to view all your users and all your roles in one big matrix where you can check off the boxes needed to assign multiple users to multiple roles all at one time. If you have the `watchtower.acl.user.viewmatrix` permission, you will be able to access the user matrix.

###### Example User Matrix
![User Matrix](http://i.imgur.com/lZMx20B.png)

When you click on each checkbox, it will inform you of the Role and the Email address of the user being selected. This way, if your page is starting to get a bit long, you won't need to scroll back up and see what role you are assigning.

Beside each username and after each role name is a link button that will take you to that show page for that specific item in case you need to see the properties of that item.

***

### User Role Sync
If you have the `watchtower.acl.user.role` permission, when you view the user index list, you will see a "Roles" button for each user. _(in the following image, the button is coloured blue and is the first in the group of buttons)_

![](http://i.imgur.com/4qb6YJi.png)

If you click on that button you will be shown which roles are currently assigned to that user and all the other roles  available to be assigned to that user. You can also click on the "Toggle Permissions" button to see what permissions the current user has associated to them through their various roles. 

![](http://i.imgur.com/om9j38U.png)

Check off the boxes as appropriate and then click the Update button to modify a users role memberships.

> :bulb: **Tip** If you look closely, you will see there is a count of Current Roles and Available Roles in parenthesis in the appropriate headers.

***