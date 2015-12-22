> :hand: **Note** About the Users Admin Pages
> ***
> For convenience (mostly during development) there is a small users admin section provided with Watchtower. While **it does allow you** to create, edit, delete, synchronize users it only allows you to do so with the **name, email (and when necessary "password") fields** from the users table in the database.

>As your app grows and takes shape you will probably have your own users page later with many more fields to manage. At that point you can change the :scroll: [Watchtower Dashboard Configuration Options](https://github.com/SmarchSoftware/watchtower/wiki/Configuration-Options) to point the link to your own users admin pages. However you are not required to do so, you can modify the views provided with Watchtower if you prefer to continue using the views provided.

## User Matrix
The user matrix is the most useful of the user pages provided with Watchtower. It allows you to view all your users and all your roles in one big matrix where you can check off the boxes needed to assign multiple users to multiple roles all at one time.

###### Example User Matrix
![User Matrix](http://i.imgur.com/lZMx20B.png)

When you click on each checkbox, it will inform you of the Role and the Email address of the user being selected. This way, if your page is starting to get a bit long, you won't need to scroll back up and see what role you are assigning.

Beside each username and after each role name is a link button that will take you to that show page for that specific item in case you need to see the properties of that item.