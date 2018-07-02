# FFmpeg
## Visual interlace inspection
    ffplay -vf separatefields -i OutputLabo_MXF-P2-DV-Ardendo_auto.mxf
        space = pause
        s = frame forward
## Audio channel mapping
    ffmbc -i input.mov -vcodec copy -acodec pcm_s16le -ac 1 -map_audio_channel 0:0:0:0:0:0 output.mov 
    -acodec pcm_s16le -map_audio_channel 0:0:1:0:1:0 -ac 1 -newaudio
# FFmbc

# BMXlib