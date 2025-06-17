# 1. \"Corporate website\" and \"Community\" modules

## 1.1. \"Corporate website\"

The website is designed for dynamic management of all elements from tables. The only hardcoded info to set up when installing COOP is the  `orga_dept_id` in `$orga_footer, $orga_dept_name, $logo` in  `/var/www/coop/a_shells/shell_core.sql`. By default, the `orga_dept_id` is set on '2' but if you have made some changes in the `orga_dept` table it can be the good value. You may have to do the same adjustments in the files of the folder `/var/www/coop/b_about`.


The info_sections table in is used to populate the various sections: T&Cs,
T&Cs, legal notices Administrative information, team composition, etc.
are linked to an organization. You can access to this table when logged as admin. The link is in the admin dashboard "INF SITE".


The management of the members of the organization allows basic
management of the members of an association. Similarly, the event module
allows basic management of events, meetings, etc.

## 1.2. \Cimmunity\" module

The \"workspaces\" module combines several modules. File paths often
need to take into account 2 parameters (e.g.: user_id and workspace_id)
to avoid breaks in display and navigation logic. The module is a basic
and unpretentious version of modules that are offered in large
applications such AS office 365 or googleworkspace. But over the years
these applications have become increasingly rich in features and are
sometimes oversized for small work communities.

The emphasis has been placed on ergonomics: joining or leaving a
workgroup is done with one click (join_0.sql, quit_0.sql). The creator
of a workgroup becomes its coordinator and is the only one who can
create a meeting, but he can also designate another or several
participants as co-coordinators, they will then also be able to create
meetings. The coordinator can decide to close the workgroup. This is
equivalent to changing its status to \"archived\" but this does not
delete it. Only supervisors will be able to permanently delete a
workspace.

The introduction of \"community\" modules in COOP contributes to the
desire to have all the tools at hand AS part of project management. We
often see a dispersion of team work between a project management
application, a messaging application, a group management application,
etc. But it is difficult to compete with dedicated applications and,
therefore, COOP modules remain very simple or even simplistic.