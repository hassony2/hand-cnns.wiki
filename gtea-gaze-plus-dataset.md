# Preprocessing

**resize the videos** 

This **highly** impacts training speed, as resizing is a bottleneck (whether using opencv or PIL) when the input and output images are too different.

Therefore, resizing the images in advance is highly advised, although the code will work without this step.

from GTEA/avi_files

`for file in *.avi; do ffmpeg -i $file -vf scale=320:240 ../resized_avi_files/$file;`

**convert from avi to list of frames**


`for file in *.avi; do mkdir "../png/${file%.*}"; done`
`cd ../resized_avi_files`
`for file in *.avi; do ffmpeg -i $file -vsync 0 ../png/${file%.*}/%010d.png; done`

`vsync 0` controls the way the frames are decoded, and the level of repetition 

**create folders**
