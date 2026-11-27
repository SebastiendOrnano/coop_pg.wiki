
# 1. COOP ?

COOP is the result of a personal project around the  monitoring of building rehabilitation projects in mix mode involving professionals and private individuals. These projects are monitored and coordinated by a network of independent associations. This explains the name of the app and the section devoted to collaborative
work. 




COOP is a 3 in 1 modular app combining a website, teams workspaces and building rehab projects management. COOP is a multilevel user app : admin, supervisor, editor, viewer, public, with a possibility of group permissions at each level. 

  * The project management module allows to monitor  project schedule through gantt charts, team composition, workhours, expenses, wastes, carbon footprint, meetings schedules, pictures gallery and documents. It includes also a geo module to manipulate and visualize geographical objects . The module include also a supervisor dashboard with various stats. 
  * The workspace module includes various tools : FAQ, forum, chat, news, events.
  * The website module includes standard features : About us, Contact form, FAQ, news, events, event registration. It includes also some tools to manage a small orgnization : members and membership follow up, document.
  * The admin panel includes the users permissions management,  a debug forum, help and process management, connexions stats, list of choices and patterns managemet. 


Disclaimer: _I am a self-taught developer. I copy and paste snippets of code found in forums or tutorials or created using AI engines. I don't even understand always what I am pasting ! A professional developer will surely be able to produce a faster and cleaner code. Your comments and suggestions are therefore welcome!_

I am not an IT pro so I choose [SQLPage](https://sql-page.com/) to develop COOP. COOP code is very simple: basic SQL queries, SQLPage base (very few custom components, no scripts), very academic query writing, very explicit file and folder names... The first version of COOP was develop with sqlite as database engine but it was not constistent with the collaborative aim of COOP, so COOP was rewrite to work on postgresql. Postgreql allows multiple connexions in the same time and postgresql offers much more features for further developments (for example : links to postgis).

COOP can be used as a template, a draft to develop more complex apps around project management, or as a set of examples to discover SQLpage.

COOP was developed with SQLpage 0.41.0, postgresql 16.11 + postgis extension, linux mint 22.3. Development tools : VSCodium, DBeaver-CE, Pandoc, Retex (*all free and open source apps, thanks to all developers !*)
