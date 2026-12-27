LANDING PAGE PICTURES

landing.json lists the pictures behind each title, in the order they play.
"photography" is Photography & Videography, "film" is Filmmaking.

TO USE A PHOTO THAT IS ALREADY ON THE SITE
Add its path to the list. There is no need to copy the photo:
    "images/photography/project-2/003.webp"
The name at the bottom comes from the project.json in that photo's folder.

TO USE A PHOTO THAT IS NOT IN A PROJECT
Put it in this folder and give it a name yourself:
    { "photo": "images/landing/my-photo.webp", "title": "My Project, 2026" }

RULES
- Put a comma after every line in a list except the last one.
- Up to 10 pictures each. Phones only show the first three.
- Wide (landscape) pictures about 2500 to 3000 pixels across work best.

OPTIONAL EXTRAS, for framing a picture
    "position": "left center"         which part stays in view
    "phonePosition": "70% center"     the same, on phones
    "zoom": 1.06                      crops in slightly, e.g. to hide black bars
    "phoneZoom": 1.2                  the same, on phones (uses "zoom" if left out)