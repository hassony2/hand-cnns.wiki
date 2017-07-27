# Preprocessing

**resize the videos** 

from GTEA/avi_files

`for file in *.avi; do ffmpeg -i $file -vf scale=320:240 ../resized_avi_files/$file;`

**convert from avi to list of frames**


`for file in *.avi; do mkdir "../png/${file%.*}"; done`
`cd ../resized_avi_files`
`for file in *.avi; do ffmpeg -i $file -vsync 0 ../png/${file%.*}/%010d.png; done`

`vsync 0` controls the way the frames are decoded, and the level of repetition 

**create folders**
