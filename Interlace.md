# Interlace
## Visual interlace inspection
    ffplay -vf separatefields -i video.mxf
        space = pause
        s = frame forward
## Automatic interlace detection
    ffmpeg -vf idet -frames:v 100000 -an -f rawvideo -y NUL -i video.mxf 2> video.txt
    
    Output:
    Repeated Fields: Neither:  5250 Top:    12 Bottom:    14
    Single frame detection: TFF:     1 BFF:  4020 Progressive:   614 Undetermined:   641
    Multi frame detection: TFF:     0 BFF:  4607 Progressive:   669 Undetermined:     0
