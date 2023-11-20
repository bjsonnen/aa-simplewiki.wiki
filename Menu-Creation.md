# Introduction
Creating a new menu is the first step to building your wiki. Each menu serves as an entry to the navbar. 

## Creating the first menu
1. To start, open your wiki module on the left side of your alliance auth installation.
2. Make sure you have the `editor_access` permission
3. You will see on the top left side of your screen a dropdown menu called "Editor". Click on it and then go to "Edit Menus".

![](https://raw.githubusercontent.com/meowosaurus/aa-simplewiki/master/images/editor_menu.png)

4. A new page will open. Slightly below the "Editor" menu you'll see a green button called "Create new menu"

![](https://raw.githubusercontent.com/meowosaurus/aa-simplewiki/master/images/menu_admin.png)

5. A form will open. You can now add your title. The title will be formatted by an internal tool and serve as both the title and url. 

![](https://raw.githubusercontent.com/meowosaurus/aa-simplewiki/master/images/menu_admin_create.png)

6. Below the title, you'll find an icon field. You can use the following link to find new icons. Use any of the following formats: `hand-spock`, `fas fa-hand-spock`, `<i class="fas fa-hand-spock"></i>`

![](https://github.com/meowosaurus/aa-simplewiki/blob/master/images/icon_external.png)

7. Below the icon, you can select the group(s) and state(s) the user has to be in to access this page. Important: The user only needs one state and one group to access the module. For example, if you select both a "Recruiter" and "Director" group and the user is only in the "Recruiter" group, he'll still get access. If the user is in the correct group but not in the correct state, he won't be able to access the page.