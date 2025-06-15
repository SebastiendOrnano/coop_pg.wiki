# 1. COOP general structure

There are many commercial or open source, no-code applications available
to meet the most classic needs expected of a web site. But there are
cases WHERE the database structure is too specific to use one of these
applications. The website must therefore be built around the database.
This is the purpose of SQLPage, a major advantage of which is that it is
a "simple code" application accessible to people whose core business is
not IT development, but who need to put a specific database online.

Putting a database online is not limited to putting the data itself
online. It also involves the development of other peripheral functions
expected of a web site:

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

-   The first group covers non-specific functions

    -   **group A suffix /a\_**: site management admin modules:
        sessions, users, info, rss\...

    -   **group B suffix /b\_**: corporate and visitor contact modules

    -   **group C suffix /c\_**: community modules: forum, chat,
        wokspaces\...

-   and a second group of files specific to COOP whose theme is the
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
a record to be archived rather than DELETEd. For tables of type users,
members, etc., data anonymization is provided, which can be used WHEN a
person requests the deletion of their personal data FROM the database.

## 2.5. Cloning modules

If a certain consistency is maintained in the naming of tables, columns,
folders and files, it is possible to create a new module, by a
succession of copy/paste/rename operations based on the structure of a
reference module. This doesn\'t mean you don\'t have to do some coding
if you add or remove columns FROM certain tables, but it does save you a
lot of time on the overall coding of the module.

# 3. Rights Permissions User privileges

## 4.1. CRUD permissions

COOP distinguishes several roles for logged-in users:

-   **viewer**: this role gives access to read internal information
    (news, agenda, FAQ) and post in the forum

-   **editor:** this role enables users to read, create and edit content

-   **supervisor**: this role allows you to read, create, edit and
    DELETE content

-   **admin**: this role is mainly dedicated to site management and has
    control over users.

Users create their own accounts and passwords. By default, they have no
role. Their permission level will be decided by the admin. There is
therefore no circulation of passwords at any time, and they are not
stored in the database (only the hash_password).

The admin is informed of account creation requests via a dedicated RSS
feed (/a_rss_feed/rss_new_users_5.sql).

Access to sql files is filtered by a specific shell component:

-   /a_shells/shell_2.sql for viewers

-   /a_shells/shell_3.sql for editors

-   /a_shells/shell_4.sql for supervisors

-   /a_shells/shell_5.sql for admins

After verifying the user\'s role, each shell calls a shell_core
(/a_shells/shell_core.sql), which displays the user\'s permissions menu.

To make it easier to find your way around files according to permission
levels, we\'ve adopted the principle of using suffixes at the end of the
file name:

-   /news_private_display_3.sql: editor file for internal news list

-   /news_private_display_4.sql: supervisor file for listing internal
    news (same AS above, but with an additional DELETE function).

-   Files with the suffix \_1₁ are files accessible to any logged-in
    user (e.g. /a_panels/panel_user_1.sql for user profile UPDATEs).

-   Files with the suffix \_0 are intermediate processing files (INSERT,
    UPDATE, DELETE) without a header.

-   Files without a suffix are files linked to site visitors who are not
    logged in (e.g. /var/www/SQLPage/b_about/orga_about.sql for the "Who
    are we?" menu).

## 4.2. Level and Group permissions

COOP includes the ability to manage 2 other types of permissions:

-   level (L): permission to access certain fields in a table, or a
    particular child table of a main table

-   group (G): permission to access all the fields in a table, but only
    part of the data.

To understand the possible usefulness of these two filters, let\'s
imagine a sports club with 2 sections: soccer and rugby:

-   members are assigned a CRUD "viewer" permission: they can consult
    internal news, post comments on the forum\... but have no access to
    player data

-   an "editor" CRUD permission is assigned to sports coaches, trainers
    and accountants

-   a CRUD "supervisor" permission is assigned to managers, the doctor
    and the financial director.

-   The player data table can be designed in 2 ways: either AS a PLAYER
    table with fields: L1_player_sport_data, L2_player_medical_data,
    L3_player_financial_data or AS a main PLAYER table (player_id,
    player_name) and 3 linked tables:L1_SPORT (player_id, sport_data),
    L2_MEDICAL (player_id, medical_data), L3_FINANCIAL (player_id,
    financial_data).

-   We THEN assign L1 permission to sports coaches, L2 to caretakers and
    L3 to accountants. This ensures that each manager only sees the data
    relevant to him or her (and avoids everyone having access to
    sensitive medical or financial data).

-   In addition, you can insert a "group" field in each table, with the
    value G1 for soccer and G2 for rugby. A G1 coach will only be able
    to consult and edit level 1 data (sports data) for soccer players.
    CREATE queries can also be set up, so that a record created by a G1
    coach will automatically take the value G1.

-   For managers, we can keep the L filter (medical data is only visible
    to a doctor), but give them access to all players, with data
    deletion rights.

The combination of the three types of permissions (CRUD, L, G) covers a
very wide range of situations.In a company, you can associate each
department with a group; in a school, you can create combinations
between classes and levels\...

## 4.3 Module rights distribution principle

Rights are distributed by section:

-   /a\_ modules: admin (5) general site administration, user
    management, debugging, \...

-   /b\_ : supervisor (4) general content, organization and member
    descriptions, event validation\...

-   /c\_ modules: all logged-in users (1) with ultimate moderation by
    the administrator (5)

-   /d\_ and /e\_ modules: editors (3) with supervisor moderation (4)

COOP does not value the L and G filters. This could have been possible
on the PRM and project modules to separate teams or assign certain teams
to certain jobs, or distribute teams according to building location.

# 5. Folders and files

## 5.1. Naming folders

Folders group together the files of a given module or sub-module (see
modular approach).

File naming is based on :

-   a suffix to identify the user\'s profile without having to open the
    file (see CRUD permissions)

-   a reminder of the table name

## 5.2. File naming

File naming is based on :

-   a term that intuitively evokes the table associated with the module,

-   a term that evokes the module component: main, archive, doc\....,

-   a term that evokes the sql query or SQLPage component,

-   a prefix that refers to the section to which the file belongs (see
    COOP general structure).

Example:

-   **my_table_main_display_4.sql** → the file can only be opened by a
    user with supervisor rights, it concerns the "my_table"
    table/module, "main" means that we\'re on the module\'s central
    processing and display that the query is either a table or list
    component,

-   **my_table_archive_display_4.sql** → the file can only be opened by
    a user with administrator rights, it concerns the "my_table"
    table/module, "archive" means we\'re on columns WHERE the value of
    "may_table_status"="archived" and display that the query is either a
    component

-   **my_table_main_create_0.sql** → the file is a processing file,
    without a header, with a CREATE request. it concerns the "my_table"
    table/module.

This leads to rather cumbersome file path names, but makes for intuitive
reading (no need to open the file to find out its contents and role) and
avoids possible confusion between modules that are almost twins (e.g.
forum and debug modules). This is particularly useful WHEN designing a
website, especially if this is done in collaborative mode.

Consistent file naming facilitates module cloning. Simply perform a
series of copy/paste/rename operations to create a new module FROM a
reference module.

## 5.3 Folder contents

The folder contains a series of files that can be referred to AS the
heart of the module, and which are identified by the term "main". For
example :

-   **my_table_main_display_4.sql**: the list or table used to display
    table data (the 4 indicates that this file can only be opened by a
    supervisor with DELETE permission).

-   **my_table_main_display_3.sql**: the list or table used to display
    table data (the 4 indicates that this file can only be opened by an
    editor with read, create and modify permissions)

-   **my_table_main_form_3.sql**: the form used to create data

-   **my_table_main_edit_3.sq**l: the form used to UPDATE data

-   **my_table_main_form_4.sql**: the form used to create data (the
    supervisor may have access to certain additional fields compared to
    the editor. For example, the supervisor controls the
    "my_table_status" field, which authorizes a record to be put online
    or archived).

-   **my_table_main_edit_4.sql**: the form used to UPDATE data

-   **my_table_main_create_0.sql**: data insertion processing in the
    database

-   **my_table_main_update_0.sql**: data insertion processing in the
    database

-   **my_table_main_delete_0.sql:** processing used to DELETE data FROM
    the database

Around the \"main\" heart of the folder, depending on the complexity of
the module, we create with the same logic the files linked to the
secondary functions:

-   **my_table_doc_display_4.sql**: if the main function of the module
    is the description of a company, the \"doc\" files concern the
    processing of documents associated with each company We can also
    have files for specific functionalities:

-   **my_table_archive_display_4.sql:** visualization of archived data

-   **my_table_anonym_0.sql**: processing to anonymize data (to avoid
    deleting data in tables with foreign key constraints)

-   **my_table_csv_0.sql**: processing for csv export of data. We can
    systematically add a 404.sql file in each folder. This is quite
    useful during development WHERE we can make mistakes on the paths.
    Some COOP folders contain a lot of files. This results FROM a choice
    to apply the principle of one function/functionality per file. A
    more compact application could be achieved by grouping several
    functions in a single file, but COOP is a learning exercise WHERE
    readability was preferred to performance.

## 5.4. File contents 

1.  The files have a typical structure:

-   a header with a filter on the user permission level (SELECT
    \'dynamic\' AS component, sqlpage.run_sql(\'a_shells/shell_5.sql\')
    AS properties;)

-   (optional) the declaration of some variables (SET my_variable =\...)

-   a navigation path: (SELECT \'breadcrumb\' AS component; ) or a
    management panel (SELECT \'datagrid\' AS component;) or
    buttons/alerts (SELECT \'button' AS component; ), (SELECT \'alert'
    AS component; ),

-   the main component: (SELECT \'form' AS component; ), : (SELECT
    \'table' AS component; ) : (SELECT \'list' AS component; ) \...with
    a link to the processing file(s) (create_0.sql, DELETE_0.sql\...)

1.  Processing files with a suffix ₀ have a simpler structure:

-   no header

-   (optional) the declaration of some variables (SET my_variable =...)

-   a SQL query: INSERT, UPDATE, DELETE

-   a return (SELECT \'redirect\' AS component,) In processing files,
    field lists are often written with one field/one line; this makes
    reading and correction easier).

# 6. Table structures

## 6.1. Naming tables and columns

The decision was made to name the columns AS explicitly AS possible,
with a reminder of the table name in the column name. This makes writing
queries more cumbersome, but on the one hand it makes them easier to
read and on the other hand it avoids ambiguities between tables
(example: user_first_name cannot be confused with member_first_name) or
confusion between the name of a column and reserved terms (example:
user_role cannot be confused with the reserved term role).

## 6.2. Table structures

If the objective is to publish data AS part of a website, the structure
of the tables must be adapted to this objective. The tables are built
around 4 types of columns:

-   primary and foreign key columns,

-   data columns,

-   data management columns,

-   metadata columns.

**Primary and foreign key columns**: they help maintain the consistency
of the database but in the management of the website they will play an
important role in writing paths for navigation FROM one screen to
another (my_file.sql?table2_id='\|\|\$table2_id)

**Data management columns** are of particular interest in the context of
a website that will serve AS a data management tool, for example:

-   the "my_table_status" field with the possible values: online, draft,
    archived will allow you to manage the publication of data.

-   the "my_table_selected" field with the possible values: yes, no will
    allow you to make selections on a group of data for batch
    modification,

-   the "my_table_public_private" field with the possible values:
    public, private will allow you to manage the publication of data
    either on the public site or for connected users.

-   The \"my_table_category\" or \"my_table_type\" fields will allow you
    to use the same table for 2 separate modules or set up filters in
    the data display.

**Metadata columns** are data that describe the data. We can therefore
describe who created the data, WHEN it was created, who it is intended
for, etc. This can be useful in certain treatments:

-   The \"created_at, updated_at\" fields will allow, for example, to
    remove events whose date has passed FROM the display,

-   the \"author_id\" and \"recipient_id\" fields will be central in the
    \"chat\" module



