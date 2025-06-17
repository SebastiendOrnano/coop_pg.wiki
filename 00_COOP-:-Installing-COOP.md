# 1. Install COOP

Installing COOP is straightforward:

-   install postgresql (version 16 or +)

-   create a user : coop with its password

-   download the entire COOP_pg folder from Github

-   paste the  COOP_pg folder into` /var/www - > /var/www/coop`

-   restore coop database from the dump file located at` /var/www/coop/a_install/dump-coop-*******.sql ;` the dump comes with few data which are necessary to use COOP : users accounts, list of choices...

-   modify the json file located at `/var/www/coop/sqlpage/sqlpage.json` to setup the password in


` "database_url": "postgres://coop:CoopPassword@localhost:5432/coop",`


- to display the correct info about your organisation, you need to set up the `orga_dept_id` in the `/var/www/coop/a_shells/shell_core.sql`. By default, the `orga_dept_id` is set on '2' but if you have made some change in the orga_dept table it can be the good value.

`SET orga_footer = `
`(SELECT CONCAT(orga_dept_name,' / SIRET: ',orga_dept_no_siret,' / Tél.: ',orga_dept_contact_phone,' / Mail: ',orga_dept_contact_mail)`
`FROM orga_dept WHERE orga_dept_id = '2');`

`SET orga_dept_name = (SELECT orga_dept_name FROM orga_dept WHERE orga_dept_id = '2');`

`SET logo = (SELECT orga_dept_logo_url FROM orga_dept WHERE orga_dept_id = '2');`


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


