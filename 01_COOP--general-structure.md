# 1. COOP general structure

There are many commercial or open source, no-code applications available
to meet the most classic needs expected of a web site. But there are
cases where the database structure is too specific to use one of these
applications. The website must therefore be built around the database.
This is the purpose of SQLPage, a major advantage of which is that it is
a "simple code" application accessible to people whose core business is
not IT development, but who need to put a specific database online.

Putting a database online is not limited to putting the data itself
online. It also involves the development of other peripheral functions
expected of a website:

-   "**admin**" function: website administration, user rights management
    and maintenance,

-   "**corporate**" function: presenting the structure that publishes
    the website: who we are, what we do, presenting our team\...

-   "**contact**" function: provide a contact and exchange interface for
    visitors: contact form, registration form, FAQ\...

-   "**interface**" function: to provide an interface for feeding and
    maintaining the database that justified the creation of the site,

-   **"community**" function: offering collaborative tools for editors
    who feed the database or produce content for the site.

COOP\'s structure is designed to meet all these functions. The folders
are logically organized, with functions identified by alphabetical
suffixes.

-   The first group covers admin functions

    -   **group A suffix /a\_**: site management admin modules:
        sessions, users, info, rss\...


-   The second group covers website and community functions

    -   **group B suffix /b\_**: corporate and visitor contact modules

    -   **group C suffix /c\_**: community modules: forum, chat,
        wokspaces\...

-   and a third group of files specific to COOP whose theme is the
    management of supported housing rehabilitation projects (interface
    function):

    -   **group D suffix /d\_**: PRM (project relationship management)
        modules

    -   **group E suffix /e\_**: PMS (project management system) modules

-   Finally, documents, images, etc. are grouped in special folders:

    -   **group X suffix /x\_**: document storage modules.

In order to put a specific database online (groups D and E), it is
necessary to ensure the development of the other components and at least
the modules of group A.

By default, CO-OP offers full functionality.

If you wish to use CO-OP only for project management (group A, D, E),
simply :

-   rename the a_panels folder → a_panels_default

-   rename the a_panels_project folder → a_panels

-   rename the a_shells folder → a_panels_default

-   rename the a_shells_project folder → a_shells

If you wish to use CO-OP solely for managing an associative or corporate
website (group A, B, C), simply:

-   rename the folder a_panels → a_panels_default

-   rename the folder a_panels_website → a_panels

-   rename the folder a_shells → a_panels_default

-   rename the folder a_shells_website→ a_shells.



# 2.COOP modular approach

## 2.1. General principle

A module is defined AS all the elements required to create a particular
functionality. Each component A, B, C, D, E corresponds to a coherent
set of modules.

## 2.2 Simple module

A simple module consists of :

-   a table

-   a simple folder (see folder contents) containing files for creating,
    editing, publishing and deleting data,

-   a link in the menu bar

-   a link in the admin, supervisor or editor administration table, as
    appropriate

Example of a simple module: news (folder /b_news), which enables
articles to be published either on the public site or on the internal
site.

## 2.3 Complex module

A complex module is made up of :

-   several tables, sometimes linked by constraints (foreign keys)

-   several folders containing files for creating, editing, publishing
    and deleting data in each table,

-   a link in the menu bar

-   a link in the admin, supervisor or editor administration table, as
    appropriate

example of a complex module: workspaces (folder /c_wokspaces), which
combines tables for forum management, chat, document sharing and meeting
organization.

## 2.4. Dependency between modules

Even for simple modules, there are dependencies:

-   all modules depend on Group A modules: users, sessions, shells,
    panels, info

-   there are dependencies between certain modules within group B (e.g.:
    members, orga_dept, events, place, place_space tables depend on
    orga)

-   certain modules in group C are dependent on tables in group B
    (meetings and workmeetings are dependent on place_space, and
    therefore on orga and orga_dept)

-   group D modules depend only on group A base modules

-   group E modules depend on group D modules and group A base modules

Dependency links can be visualized by browsing through tables to
identify references to an external table, often (but not always) to a
foreign key.

The deletion of certain records in a table implies the deletion of
related records in other tables. In this case, COOP systematically
displays a warning message before deleting a parent record. A
"my_table_status" field has been introduced in most tables. This allows
a record to be archived rather than deleted. For tables of type users,
members, etc., data anonymization is provided, which can be used WHEN a
person requests the deletion of their personal data FROM the database.

## 2.5. Cloning modules

If a certain consistency is maintained in the naming of tables, columns,
folders and files, it is possible to create a new module, by a
succession of copy/paste/rename operations based on the structure of a
reference module. This doesn\'t mean you don\'t have to do some coding
if you add or remove columns from certain tables, but it does save you a
lot of time on the overall coding of the module.

-   the \"author_id\" and \"recipient_id\" fields will be central in the
    \"chat\" module



