# 1. \"Corporate website\" and \"Community\" modules

## 1.1. \"Corporate website\"

The website is designed for dynamic management of all elements from tables. The only hardcoded info to set up when installing COOP is the  `orga_dept_id` in `$orga_footer, $orga_dept_name, $logo` in  `/var/www/coop/a_shells/shell_core.sql`. By default, the `orga_dept_id` is set on '2' but if you have made some changes in the `orga_dept` table it can be the good value. You may have to do the same adjustments in the files of the folder `/var/www/coop/b_about`.

The info_sections table in is used to populate the general and legal info about your organisation: T&Cs, T&Cs, legal notices, administrative information, etc. You can access to this table when logged as admin. The link is in the admin dashboard "INFO SITE". 

All other info are managed through the supervisor panel : FAQ, organisation and departments, members, news, events, places.
 
COOP allows basic management of the members of an association or a small enterprise : profile, function in the organisation... In the case of an association, you can follow up the membership with the column `date_last_subscription`.  

The event module allows basic management of events, meetings : date, places, map, location, registration, fees... 

The news module is set up on a 3 months display parameter.

## 1.2. "Community" module

The \"workspaces\" module combines several modules. The module is a basic
and unpretentious version of modules that are offered in large
applications such as office 365 or googleworkspace. But over the years
these applications have become increasingly rich in features and are
sometimes oversized for small work communities.

The emphasis has been placed on ergonomics: joining or leaving a
workgroup is done with one click (`join_0.sql`,` quit_0.sql`). The creator
of a workgroup becomes its coordinator and is the only one who can
create a meeting, but he can also designate another or several
participants as co-coordinators, they will then also be able to create
meetings. The coordinator can decide to close the workgroup. This is
equivalent to changing its status to \"archived\" but this does not
delete it. Only supervisors will be able to permanently delete a
workspace.

The module includes also a general forum, a debug forum (to improve the website or the COOP app) and a chat which is one-to-one forum.

The introduction of \"community\" modules in COOP contributes to the
desire to have all the tools at hand as part of a project management. We
often see a dispersion of team work between a project management
application, a messaging application, a group management application,
etc. But it is difficult to compete with dedicated applications and,
therefore, COOP modules remain very simple or even simplistic.