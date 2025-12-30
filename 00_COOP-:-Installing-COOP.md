# 1. Install COOP

Installing COOP is straightforward:

-   install postgresql (version 16 or +)

-   create a user : coop with its password

-   download the entire COOP_pg folder from Github

-   paste the  COOP_pg folder into` /var/www - > /var/www/coop`

-   fetch the last release of sqlpage.bin at [SQLpage repo](https://github.com/sqlpage/SQLPage/releases) and paste it in the folder `/var/www/coop/sqlpage`

-   restore coop database from the dump file located at` /var/www/coop/a_install/dump-coop-*******.sql ;` the dump comes with few data which are necessary to use COOP : users accounts, list of choices...(*You may have to adjust the beginning of the file about the users and roles*)

-   modify the json file located at `/var/www/coop/sqlpage/sqlpage.json` to setup the password in


` "database_url": "postgres://coop:CoopPassword@localhost:5432/coop",`


- to display the correct info about your organisation, you need to choose the "master" orga_dept from the admin panel (so you have first to fill all informations regrding your organisation)`.

-   set up write permissions on the sub-folders with an "x\_" prefix (these
    are used to download documents or images)

-   in the terminal, go to the COOP folder:` /var/www/coop`

-   in the terminal, launch SQLPage: `/var/www/coop/sqlpage/sqlpage.bin`

-   *you can create a sevice to launch sqlpage when starting you computer [see the post](https://github.com/sqlpage/SQLPage/discussions/603)*

-   in your browser, go to: `http://localhost:8080/`

# 2. Start the tour.

COOP comes with several preset user accounts :

-   admin1@coopcoop.net, admin2@coopcoop.net, admin3@coopcoop.net

-   supervisor1@coopcoop.net, supervisor2@coopcoop.net, supervisor3@coopcoop.net

-   editor1@coopcoop.net, editor2@coopcoop.net, editor3@coopcoop.net

-   viewer1@coopcoop.net, viewer2@coopcoop.net, viewer3@coopcoop.net,


**all accounts are using the same password: CoopCoop1@**

Playing with differrent accounts can be usefull to test the collaborative tools : forum, chat, event.

To create new users,you need to use the sign up form in the menu "connect" then log as admin to set the rights of the new user in the menu "NEW USERS" in the admin dashboard panel.


# 3. To learn more about COOP and SQLpage

When logged as admin, in the admin panel, you will find a "Help Dev" menu with COOP on-board
documentation. you will find also a complete description of COOP [in the wiki in github ](https://github.com/SebastiendOrnano/coop_pg/wiki).

 [SQLapge is well documented](https://sql-page.com/documentation.sql) ; you may find good examples also in [Learn SQLPage](https://learnsqlpage.com/).


