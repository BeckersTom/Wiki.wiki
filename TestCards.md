# Testvideos
## Standard testvideos
    ffmpeg
## Custom made testvideos
    ffmpeg -vf idet -frames:v 100000 -an -f rawvideo -y NUL -i video.mxf 2> video.txt
    