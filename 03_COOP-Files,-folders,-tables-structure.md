
# 1. Folders and files

## 1.1. Naming folders

Folders group together the files of a given module or sub-module (see
modular approach). example : 

``/a_panels``

File naming is based on :

-   a suffix to identify the user\'s profile without having to open the
    file (see CRUD permissions)

-   a reminder of the table name

## 1.2. File naming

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
    table/module, "archive" means we\'re on columns where the value of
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
series of copy/paste/rename operations to create a new module from a
reference module.

## 1.3 Folder contents

The folder contains a series of files that can be referred to as the
heart of the module, and which are identified by the term "main". For
example :

-   **my_table_main_display_4.sql**: the list or table used to display
    table data (the 4 indicates that this file can only be opened by a
    supervisor with DELETE permission).

-   **my_table_main_display_3.sql**: the list or table used to display
    table data (the 4 indicates that this file can only be opened by an
    editor with read, create and modify permissions)

-   **my_table_main_form_3.sql**: the form used to create data

-   **my_table_main_edit_3.sq**l: the form used to update data

-   **my_table_main_form_4.sql**: the form used to create data (the
    supervisor may have access to certain additional fields compared to
    the editor. For example, the supervisor controls the
    "my_table_status" field, which authorizes a record to be put online
    or archived).

-   **my_table_main_edit_4.sql**: the form used to update data

-   **my_table_main_create_0.sql**: data insertion processing in the
    database

-   **my_table_main_update_0.sql**: data insertion processing in the
    database

-   **my_table_main_delete_0.sql:** processing used to delete data from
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
    useful during development where we can make mistakes on the paths.
    Some COOP folders contain a lot of files. This results from a choice
    to apply the principle of one function/functionality per file. A
    more compact application could be achieved by grouping several
    functions in a single file, but COOP is a learning exercise where
    readability was preferred to performance.

## 1.4. File contents 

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

# 2. Table structures

## 2.1. Naming tables and columns

The decision was made to name the columns as explicitly as possible,
with a reminder of the table name in the column name. This makes writing
queries more cumbersome, but on the one hand it makes them easier to
read and on the other hand it avoids ambiguities between tables
(example: user_first_name cannot be confused with member_first_name) or
confusion between the name of a column and reserved terms (example:
user_role cannot be confused with the reserved term role).

## 2.2. Table structures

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
a website that will serve as a data management tool, for example:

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
describe who created the data, when it was created, who it is intended
for, etc. This can be useful in certain treatments:

-   The \"created_at, updated_at\" fields will allow, for example, to
    remove events whose date has passed FROM the display,

-   the \"author_id\" and \"recipient_id\" fields will be central in the
    \"chat\" module