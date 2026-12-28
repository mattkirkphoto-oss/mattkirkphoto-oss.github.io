PHOTOGRAPHY PAGE

photography.json sets the statement, the groups, the order of the projects
and which project is the big full-screen hero at the top of each group.

"title"      the name of the group
"hero"       the folder of the project shown full screen
"projects"   the folders of the other projects, in the order they appear

TO CHANGE THE ORDER
Move the names around in the list. Move a whole group up or down to change
the order of the groups.

TO CHANGE THE HERO
Swap the name in "hero" with one from "projects".

TO ADD A PROJECT
Make its folder here with its photos and project.json, then add the folder's
name to a group. A project that is not in any group is not shown.

WHICH PHOTO IS USED
The hero, the project's picture and the opening photo inside the project are
all the cover you set for it: cover.webp in its folder, or whatever "cover"
says in its project.json. To use a different photo for the hero, write:
    "hero": { "project": "project-4", "photo": "007.webp" }

OPTIONAL EXTRAS, for framing the hero. Put them inside the same { }:
    "position": "center 30%"          which part stays in view
    "phonePosition": "70% center"     the same, on phones
    "zoom": 1.3                       crops in closer (1 is normal)
    "phoneZoom": 1.3                  the same, on phones

FRAMING THE OPENING PHOTO INSIDE A PROJECT
Optional lines for that project's own project.json. Without them it is framed
the way it is on the main page. The Website Editor can set them for you.
    "pagePosition": "50% 20%"         which part stays in view
    "pageZoom": 1.2                   crops in closer (1 is normal)
    "pagePhonePosition" and "pagePhoneZoom"   the same two, on phones

RULES
- Put a comma after every item in a list except the last one.
- If the page shows one plain grid with no groups, there is a typo in the file.

THE FOLDERS
    project-1   RADIANCE
    project-2   Churchill College June Event
    project-3   Booze for Jews 2026
    project-4   Varsity Fashion Editorial
    project-5   Cambridge Fight Night
    project-6   Twelfth Night
    project-7   Found Sounds x Cambridge University Techno Society
    project-8   CUDS Promotional Shoot
    project-9   Churchill College Marriage Formal
    project-10  Graduation Photos
    project-11  'Follies' Production Photography
    project-12  Les Miserables Production Photography
