VIDEOGRAPHY PAGE

videography.json sets the big set of films at the top, and the videos under it.

THE SET (the fashion show films)
"title"      small line at the top right
"heading"    the heading beside the statement
"statement"  the director's statement
"total"      how many films there will be in the end. The ones that are not
             in "projects" yet show as "Soon"
"projects"   the folders of the films that are out, in order

TO ADD THE NEXT FILM
1. Make its folder here (say project-6) with a project.json. Copying the one in
   project-1 is the easiest start.
2. Put its Vimeo number in "gallery".
3. Add "project-6" to "projects" inside "set", and to the "projects" at the bottom.

THE OTHER VIDEOS
"heading"    the heading above them, now "Events"
"projects"   every video on the page, in order. A folder that is not listed
             is not shown, but nothing is deleted.

IN EACH FILM'S project.json
"shortTitle"    the big name in the set
"description"   the words about the film
"credits"       [ { "role": "Edited by", "name": "Matt Kirkham" } ]
"gallery"       [ { "vimeo": "1248319971" } ]
"shape"         the shape of the finished film, "3:2" or "16:9", so it is never cropped
"cover"         your own picture. Without one, the picture from Vimeo is used.
"coverTime"     only a note of which second of the film that picture was taken from
"thumbPosition" which part stays in view, for example "50% 32%"
"thumbZoom"     how far to zoom in, 1 is not at all
"thumbPhonePosition" and "thumbPhoneZoom"  the same two, for phones
"previewStart"  where the silent preview starts, in seconds
"previewLength" how many seconds it plays, 10 if you leave it out

RULES
- Put a comma after every item in a list except the last one.