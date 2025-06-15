
# 1. Tips and tricks

COOP is based on the basic version of SQLPage, without scripts,
home-made components or advanced functions. There are therefore certain
situations that require finding workarounds. These mainly reside in the
structure of the tables with the use of columns specifically created to
facilitate data management and query construction. The following tips
and tricks are not necessarily completely orthodox and sometimes involve
\"tinkering\".
## 1.1. orga/orga_dept, place/place_space, building/building_room

The \"corporate\" section of COOP (section B) describes the structure
that is responsible for publishing the website. In COOP, it has been
planned that this structure can have \"departments\". If we take the
example of a sports club, it could have a football section and a rugby
section. Intuitively we could organize the link between the orga and
orga_dept tables:

-   the club → orga_id=1

-   the football section → orga_id=1, orga_dept=1

-   the rugby section → orga_id=1, orga_dept=2

In fact, this poses some problems to formulate in a single SQL query
several cases such as, for example, taking into account clubs that are
not organized with sections (should the players be attached to the club
or to the section?\...). This requires queries on the orga table and on
the orga_dept table. There are several ways to get around the problem.
In COOP, the principle adopted is to systematically create a fictitious
department, labeled \"main\":

-   the club → orga_id=1, orga_name= \"sporting club\"

-   the \"main\" section → orga_id=1, orga_dept=1, dept_type= \"main\",
    dept_name = \"sporting club\"

-   the football section → orga_id=1, orga_dept=2, dept_type= \"dept\",
    dept_name= \"foot\"

-   the rugby section → orga_id=1, orga_dept=3, dept_type= \"dept\",
    dept_name= \"rugby\"

All queries will therefore target the department level. The creation of
a \"main\" department will facilitate and clarify processes such AS the
attachment of players to their sports section and club management
employees to the \"main\" section (this avoids having to manage the
attachment of certain employees to the orga table and others to the
orga_dept table). The principle adapts well to a company with a head
office and establishments or a school with several classes.

The same principle is applied for managing places. Using a place_spaces
table allows you to manage situations WHERE an organization has several
places or several rooms in the same building (case of a school), several
fields on the same sports center. Creating a place in the places table
(place_id=1, place_name= "my_place") automatically creates a space in
the spaces table (space_id=1, place_id=1, space_type= "main",
space_name= "my_place"). The functioning of forums is also based on
labeling the first message AS "main" the other messages can be qualified
as "post". The principle used turns out to be quite robust, but it has a
counter-intuitive dimension WHEN using COOP for an organization that
does not have a department or a single place. The footer of the COOP
website home page is based on a query on orga_id=1, orga_dept_id=1. The
same goes for the content of the sections of the \"about\" menu which is
based on the \"info_sections\" table. The principle allows us to
consider making the \"about\" menu more sophisticated, for example, to
present the profile of the players in each section or the students in
each class.

## 1.2. Forum, debug, chat

These three modules are based on the same tables: forum_topics,
forum_messages. Filtering between forums is done using the
\"forum_type\" column. Forum and Debug are almost twin modules. They are
distinguished only by their purposes: general discussion in one case and
bug reporting in the other. Some columns (debug_target) will not be used
in forum and the category choices will be different. Chat is
distinguished by the use of two metadata columns author_id and recipient
which allow to limit exchanges on the forum to 2 people. The
forum_topics table includes columns workspace_id, forum_group which
allow to create forums for participants of a workspace or a group of
users (see notion of group in the rights and permissions section).

## 1.3. Choice list. Pattern

The choice lists in the drop-down menus are driven FROM 2 tables under
the administrator\'s control. This ensures consistency in the lists and
the ability to change these lists without having to intervene on the
files. Similarly, the RegEX rules are driven FROM a table under the
administrator\'s control. This allows them to be changed if necessary.

## 1.4. RSS

In the base version of SQLPAGE (without scripts), it is not possible to
send notifications to an admin or supervisor FROM SQLPage FROM the
creation of a record. The admin must therefore, for example, consult the
list of pending accounts to unlock the rights of new users. To avoid
having to consult this list every hour, RSS feeds have been created in
COOP (folder /a_RSS-feed). The admin can THEN paste the link into his
Thunderbird-type mail client and he will be informed at the rate he has
set (every hour, once a day, etc.) of a new registration on the site.
The RSS feed configuration files must be coded by hand, but COOP
integrates an RSS module for describing these feeds, which allows them
to be displayed either in the \"about\" menu for general public feeds or
in the admin, supervisor, editor administration panels.

## 1.5 Purging document and image files 

1.  In COOP, it is possible to attach documents to an organization, a
    work group, a building, etc. AS a precaution, a limit of 5 MB has
    been set for the size of documents, but the accumulation of all
    documents can unnecessarily load the server in the long run. WHEN
    you DELETE a record linked to a document, you DELETE the document
    description metadata but not the file itself. Without a script, it
    is not possible to trigger the deletion of the file at the same time
    AS the deletion of the record. To get around the problem, a
    \"files_to_erase\" table has been provided that stores the URLs of
    the files to be DELETEd. The admin can THEN periodically purge the
    server of unnecessary files. The procedure has been described, which
    is based on the \"step\" component of SQLPage.
