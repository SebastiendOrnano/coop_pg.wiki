# 1. PRM: Project Relationship Management

The acronym CRM: Customer Relationship Management is well known. The CRM
approach is most often based on a binary relationship: seller <-> buyer, but a
project is often a team effort and tools based on a binary relationship
are not enough.

In the PRM approach we find the classic tables of address books for
individuals (PRM1) and legal entities (PRM2). In COOP, we detail the
employees who are the individuals linked to a legal entity, as in the
HRM (human resources management) databases. This allows COOP to be used,
for example, to form teams of players or manage the distribution of
students in the classes making up a school. 

COOP introduces another table, that of groups (PRM3) which allows all sorts of combinations:
between individuals (a couple, a family, a group of volunteers), between
companies (consortium, etc.), between companies and individuals. This
table then allows you to solve problems on the construction intervention
side. Indeed, a house is often owned not by one person but by a couple.
You may also have to do work in a home shared by roommates. During the
work, it is common for companies to temporarily join forces to respond
to a call for tenders. In the specific case of COOP, we analyze the
monitoring of construction sites carried out by a family and craftsmen.
The PRM3 table allows you to manage situations such as the constitution
of a sports team including, depending on the case, only amateur players
or players and employees of the sports club.

# 2. Project module

## 2.1. Project module: general orientation

CO-OP is primarily designed to manage and analyze building renovation
projects involving mixed teams of professionals and non-professionals
(ARA: auto réhabilitation accompagnée). CO-OP can also be used to
monitor all aspects of a project: material and service flows, working
hours, carbon footprint, waste flows, etc.

CO-OP can, however, be transposed to other types of project structured
around the notion of work packages/tasks and sequences/tasks.

Another aspect of CO-OP is that it offers a virtual workspace, a "hub"
around the project, with modules for scheduling meetings, managing
documentation and a forum. This avoids the dispersion often seen between
a project management tool, documents scattered here and there, a
separate messaging tool\...

CO-OP does not target complex projects. It favors a sober, ergonomic
interface as a possible alternative to project management with excel® or
calc® spreadsheets. These tools are very easy to use, but have their
limitations. SQLPAge, which allows you to use a real database, overcomes
these limitations. It is therefore aimed at a public of individuals
carrying out a self-renovation or self-build project, or an association
supporting individuals in this type of approach.

## 2.2 Project module: functionalities

### 2.2.1. Project management dashboard

Project data can be tracked at the level of the entire project, or at
the level of each workpackage. Users with supervisor rights can view through a datagrid dasboard :

-   timeline planning (planning and actual) with Gantt charts

-   expenses incurred, with details by expense type and schedule

-   overall carbon footprint of materials used (based on ienes catalog
    data)

-   total working time, by sequence, by participant

-   waste by work phase, by type and destination

-   building location

-   photos of buildings and rooms.

### 2.2.2. Project management tools

All logged-in users with supervisor or editor rights can :

-   create and modify data concerning projects, work packages and
    sequences,

-   create and participate in meetings and discussion forums,

-   share documents,

-   describe buildings where work is to be carried out,

-   manage building-related pictures and plans.

## 2.3. Project module: structure

In CO-OP, projects are made up of wokpackages, which group together
worksequences. Workpackages are coherent work packages: civil
engineering, structural work, carpentry, plumbing, etc. Worksequences
are the actual site sequences.

Project management is based on :

-   the **project list (project_main_display)** with the list of
    projects + elements common to all projects: materials base needed to
    calculate carbon footprints, meeting venues,

-   the **"hub" of each project (project_hub_display)** in three
    sections:

    -   a dashboard (accessible only to supervisors) with summary data
        on planning, expenses, carbon footprint, work times\...

    -   a management area for managing work packages, buildings,
        meetings and documents

    -   a list of work packages

    -   the **hub for each workpackage (workpackage_hub_display)** in three
    sections:

    -   a dashboard (accessible only to supervisors) with summary data
        on scheduling, expenses, carbon footprint, work times\...

    -   a management area for managing sequence batches, expenses,
        participants, waste and materials

    -   a list of sequences

## 2.4. Project module: rights management

Projects are managed by supervisors and editors.

Supervisors have full rights (CREATE, UPDATE, DELETE) over projects and
project elements. They have a "dashboard" section in the project hub.
They can download working times by sequence or by participant.

Editors cannot create projects, but they can create all the elements of
a project: workpackage, worksequence, building, meeting, document. They have no DELETE rights.

It would be possible to quickly configure CO-OP to set access filters
according to project type. In this way, projects could be distributed
among editors according to the nature of the project or their
geographical location. To do this, simply add a G column in the project
table, a G input field when creating a project and THEN add a G
condition to the project display. We would then set editors\' rights to
G1, G2, G3\... They would THEN only be able to work on projects
corresponding to their group.

## 2.5.Project module: tips and tricks

**Workpackage - main**: the creation of a new project automatically
triggers the creation of a "main" work package. This serves as a general
framework for analyzing the project\'s progress. It is given the total
duration of the project. The participants in this work package will be
the project owner(s), project manager(s) and design office(s)\....
General expenses and fixed expenses can be recorded: building permit
fees, design fees, etc. Once this first batch has been filled in, the
real work packages can be created.

**Workpackage - planning**: The mechanics of this module are based on
the start date (planned or actual) and duration (planned or actual) of a
work package. The end date (planned or actual) is calculated directly
from these two data. A work package may be independent or linked to a
parent work package. In this case, the planned start date is
automatically calculated from the planned end date of the parent work
package.

If the planned start date or duration of a work package that is the
parent of one or more other sprints is modified, the planned start dates
will be recalculated via a recursive CTE.

The work package schedule is visualized via the "chart" component in the
form of a GANTT graph.

Custom components have been added so it is possible to click on a bar in the wokpackage and worksequence timeline charts to jump from the chart to the edit form. To make it work a link should be added in /e_project_stats/stat_project_timeline_display_4.sql and in /var/www/sqlpage/e_project_workpackage_stats/stat_workpackage_timeline_display_4.sql and choose "chart1" and "chart2" as component. The custom handlebars have been added in the template folder in the sqlpage folder : /var/www/sqlpage/sqlpage/templates/chart1.handlebars.

If you wish to mark milestones in the project\'s progress, you can
create one-day work packages which will enable you to visualize these
milestones in the calendar.

You can then go to the "meeting" module to set the date of the
corresponding site review meeting.

**Documents:** a distinction is made between local documents, stored on
the server, and online documents, stored on a remote server. This
enables a project team to work collaboratively on a document such as
google doc®, office365® or framapad®.

**Meetings:** Registration and deregistration is very simple for
logged-in users; it is also possible to register outsiders from the PRM1
or PRM2 address books. Experience has taught us that project team
meetings often change date, time, place or content. We have therefore
included an alert system with a notification icon on the meeting list.
CO-OP does not include an e-mail invitation system. However, it would be
possible to implement this functionality (see
https://github.com/sqlpage/SQLPage/discussions/842 contribution based on
the use of the sqlpage.fetch_with_meta function).

**Meetings (coordinator)**: when an editor creates a meeting, he becomes
its coordinator and can edit it for modification.

**Buildings:** when a building is created, a room of the same name is
automatically created, with the rank of "main". From then on, we only
work at part level.The "main" part refers to the building as a whole.

**Building location:** click on the building to view its location on a map.

**Picture mangement** : in the field of building rehabilitation it is quiet important to have pictured of every detail. Pictures are attached at the room level level (the "main" room discribe the building as a whole).

**Geometric/geopgraphic description of buildings:** the present version of CO-OP does not allow
buildings to be integrated into a geographic information system (GIS).
However, it is possible to enable postgis as an extension of Postgresql and therefore develop modules to ensure
this integration.

**Worksequence (duration):** by default, CO-OP establishes the duration
of a work sequence by the difference between the end time and the start
time.However,(_an alternative could be  to set up a calculation based on the_
_duration declared for each sequence_). A worksite sequence is a maximum of
24 hours.The sequence start date also acts as the sequence end date.

For a detailed analysis, it is preferable to sequence working times as
close as possible to the actual time. For example, a morning sequence
from 7:30 to 12:00 and an afternoon sequence from 13:30 to 17:00, rather
than a single sequence from 7:30 to 17:00. The time grain is 15 minutes,
which is already very fine on construction sites whereE calculations are
usually made by the hour, half-day or day.

**CSV:** CO-OP\'s CSV component enables you to export worksequence
details by work package, by sequence or for a specific participant.This
is made possible by a set of links between 6 tables, which would have
been very difficult to achieve in a simple spreadsheet.

**Participants :** Workpackages and woksequences are all linked to
participants. These are selected from the PRM1, PRM2 and PRM3 tables.
The type of participation depends on the project level:

-   participants → workpackage "main": project owner, assistant project
    owner, architect, prime contractor, bank\...

-   participants → standard workpackage: companies, consortium of companies

-   participants → worksequence: company, company employee,
    non-professional stakeholders: project owner, family member,
    self-help group, volunteer.

In CO-OP, there are 2 separate participant tables
(workpackage_participants and worksequences_participants). We could have
imagined a single table with a filter according to the type of
participation, but this would complicate the structuring of input forms
and display tables without providing any additional information.

To enter participants in a project, it is therefore necessary to have
created them upstream in the prm1, prm2 or prm3 tables, as appropriate.

**Expenses**: the follow up of expenses is done at the workpackage level. It is a basic recording module. The date of the invoice is the reference date of the expense.

**Carbon footprint**: Carbon footprints are now required for new
buildings, and will be increasingly used in the future. Calculating the
carbon footprint of a construction project requires a link between
design tools (architectural design software with the creation of
quantities for each type of material), a reference database on the
carbon footprint of each material (in France, the [ienes
database](https://base-inies.fr/consultation/recherche-fdes)) and
calculation software to establish the final footprint. This calculation
follows strict rules, including the use of approved software. CO-OP
falls far short of these requirements. It can only provide an
approximate assessment of an operation\'s carbon footprint. CO-OP\'s
carbon footprint section is intended for educational purposes, with no
regulatory pretensions. To draw up a balance sheet for an operation, you
first need to supply the local database with the carbon footprint of the
materials used. To do this, you need to list the materials used, consult
the ienes database to retrieve the link to the file, the functional unit
used, and the value of the global carbon equivalent indicator for a
functional unit of the material concerned. You can then create a record
in CO-OP.Then, when you\'re in a work package, you can establish the
quantity of materials consumed. To establish this quantity, we can
either use the plans as a basis for planning, or use actual material
purchases as a basis. The functional unit of the ienes database does not
always correspond to the reality of the project (for example, the carbon
footprint of a material is estimated for 1 m² on a 30cm thickness
where the implementation was carried out on a 20cm thickness).In this
case, the regulations require that the higher value be applied (in the
example, calculate as if the wall were 30cm thick). As CO-OP\'s aim is
not to comply with regulations but to provide an educational estimate,
we apply a rule of three to bring the carbon footprint calculation as
close as possible to the actual quantity of material. Furthermore, for
the sake of simplicity, the calculation only takes into account the
overall carbon footprint of materials, where it would be possible to
develop the calculation on other indicators present in the ienes
database.

**Construction site waste management:** the management of construction
site waste is now mandatory. CO-OP includes a module for this purpose.
The module combines an analysis of waste destination (reuse, recycling,
etc.), value (product or expense) and the carbon footprint of the waste,
which may have to be subtracted FROM the operation\'s overall carbon
footprint.