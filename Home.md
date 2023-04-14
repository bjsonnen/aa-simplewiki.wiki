
# Before you begin
After you've installed the aa-simplewiki plugin, make sure to add the `simplewiki | general | Can access this app` to correct state.

If you now click on "Wiki", you will get an error saying that there are no menus. Let's create one.

# Creating our first menu
1. Navigate over to `https://{your_auth_url_here}/admin`, login, scroll down until you find "SimpleWiki App".

2. Now click on "MenuItem" and on the top right side, click on "Add Menu Item"

3. You should now see a few text fields. As of this writing, there are 5 fields:

![](https://i.imgur.com/7Bd31QJ.png)

* `Index` is the number after which the menu-bar is sorted. The lower the number the further left it will be. Important note: The lowest menu will always be the standard page, meaning if someone clicks on the left menu side on "Wiki", they'll end up on this page.
* `Title` is the text that will appear on the menu bar. 
* `Icon` is an optional field that gives you the ability to select an icon for your new menu. You can choose a free icon from `https://fontawesome.com/v5/search`. Important: The format for the icon should always be similar to `fas fa-hand-spock` and shouldn't include any HTML code.
* `Path` is an important field, as this will be the URL path for your menu. So if I'd name my menu "welcome", the url would be `https://auth.localhost/simplewiki/welcome/`
* `Group` is an optional field. You can use this field to specify any alliance auth group. Only people inside that group will be able to access the menu, no matter if superadmin or not. Important: This name has to be **exactly** the same. 

Here is my new menu:

![](https://i.imgur.com/WBC4RPT.png)

![](https://i.imgur.com/1Iq7tyV.png)

# Creating your first section

1. Navigate over to `https://{your_auth_url_here}/admin`, login, scroll down until you find "SimpleWiki App".

2. Now click on "SectionItem" and on the top right side, click on "Add Section Item"

3. You should now see a few text fields. As of this writing, there are 5 fields:

![](https://i.imgur.com/yfGUkVp.png)

* `Title` is the text that will appear as the header of your section.
* `Menu Path` this is the menu you want the section to link to. The name need to be exactly the same MenuItem -> Path. In my case, it would be `welcome`.
* `Index` is the number after which the page is sorted. The lower the number the further to the top it will be. 
* `Icon` is an optional field that gives you the ability to select an icon for your new section. You can choose a free icon from `https://fontawesome.com/v5/search`. Important: The format for the icon should always be similar to `fas fa-hand-spock` and shouldn't include any HTML code.
* `Content` is the text that will be displayed below the title. You can use HTML code. 

Here is my new section:

![](https://i.imgur.com/0Pp0pIQ.png)

![](https://i.imgur.com/lm59xMh.png)