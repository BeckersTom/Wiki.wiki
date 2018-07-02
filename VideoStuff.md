# FFmpeg
## Visual interlace inspection
    ffplay -vf separatefields -i OutputLabo_MXF-P2-DV-Ardendo_auto.mxf
        space = pause
        s = frame forward
## Audio channel mapping
    ffmpeg -i Vantage4_VRT.mxf -ar 44100 -map 0:0 -map 0:1 -map 0:1 -map 0:1 -map 0:1 -c:v copy -map_channel 0.1.0:0.1 -c:a:0 pcm_s24le -map_channel 0.1.0:0.2 -c:a:1 pcm_s24le -map_channel 0.1.0:0.3 -c:a:2 pcm_s24le -map_channel 0.1.0:0.4 -c:a:3 pcm_s24le D:\Temp\outputffmpeg_44100.mov

# FFmbc
## Audio channel mapping
    ffmbc -i input.mov -vcodec copy -acodec pcm_s16le -ac 1 -map_audio_channel 0:0:0:0:0:0 output.mov -acodec pcm_s16le -map_audio_channel 0:0:1:0:1:0 -ac 1 -newaudio


# BMXlib