# allglory2God.github.io
Personal Photography Portfolio — film photography by All Glory To God.

## How the files are organized

```
index.html          Home page
about.html          About page
gallery.html        Gallery page (one card per gallery)

galleries/          One page per gallery
  pasadena-los-angeles-2026.html
  saint-basils-koreatown-2026.html
  mexico-city-2024.html

photos/
  home/             Home page background
  <gallery-name>/   One folder per gallery:
    *.jpeg            large versions (shown full screen)
    thumbs/           small versions (shown in the grid)
    originals/        untouched original scans
```

New photos can be uploaded anywhere in the repo; they get moved into
the right `photos/<gallery-name>/` folder when they're added to a gallery.
