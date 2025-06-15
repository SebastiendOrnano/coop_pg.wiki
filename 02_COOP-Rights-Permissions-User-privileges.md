# 1. Rights Permissions User privileges

## 1.1. CRUD permissions

COOP distinguishes several roles for logged-in users:

-   **viewer**: this role gives access to read internal information
    (news, agenda, FAQ) and post in the forum

-   **editor:** this role enables users to read, create and edit content

-   **supervisor**: this role allows you to read, create, edit and
    delete content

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
    user (e.g. /a_panels/panel_user_1.sql for user profile updates).

-   Files with the suffix \_0 are intermediate processing files (INSERT,
    UPDATE, DELETE) without a header.

-   Files without a suffix are files linked to site visitors who are not
    logged in (e.g. /var/www/SQLPage/b_about/orga_about.sql for the "Who
    are we?" menu).

## 1.2. Level and Group permissions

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

## 1.3 Module rights distribution principle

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