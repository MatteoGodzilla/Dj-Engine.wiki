Dj-Engine expects that songs will have a specific folder structure for songs.
For version 1.5 the recommended file sturcture is the following:

```
Root of the song folder
    ↳ song.json (metadata file according to djhsongjson: https://github.com/MatteoGodzilla/djhsongjson)
    ↳ DJ_EXPERT.xmk   (chart file for Expert difficulty)
    ↳ DJ_HARD.xmk     (chart file for Hard difficulty)
    ↳ DJ_MEDIUM.xmk   (chart file for Medium difficulty)
    ↳ DJ_EASY.xmk     (chart file for Easy difficulty)
    ↳ DJ_BEGINNER.xmk (chart file for Beginner difficulty)
    ↳ red.ogg   (audio stem for red lane)
    ↳ green.ogg (audio stem for green lane)
    ↳ blue.ogg  (audio stem for blue lane)
    ↳ album1.png  (album art for the first disc) (optional)
    ↳ album2.png  (album art for the second disc) (optional)
```

If album art pngs are not available, the default menu vinyl will be shown instead

In case these files are not found (or converted for a prior version), there is a fallback structure:
```
Root of the song folder
    ↳ song.ini (metadata file)
    ↳ chart.xmk (chart file for Expert difficulty)
    ↳ song.ogg (audio stem for the three lanes together)
```