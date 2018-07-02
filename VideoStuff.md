# FFmpeg
## Visual interlace inspection
    ffplay -vf separatefields -i OutputLabo_MXF-P2-DV-Ardendo_auto.mxf
        space = pause
        s = frame forward
## Audio channel mapping

    ffmpeg.exe -i Vantage4_VRT.mxf -map 0:0 -map 0:1 -map 0:1 -map 0:1 -map 0:1 -c:v copy -map_channel 0.1.0:0.1 -c:a:0 pcm_s24le -map_channel 0.1.0:0.2 -c:a:1 pcm_s24le -map_channel 0.1.0:0.3 -c:a:2 pcm_s24le -map_channel 0.1.0:0.4 -c:a:3 pcm_s24le D:\Temp\outputffmpeg_48000.mxf

    ffmpeg -i Vantage4_VRT.mxf -ar 44100 -map 0:0 -map 0:1 -map 0:1 -map 0:1 -map 0:1 -c:v copy -map_channel 0.1.0:0.1 -c:a:0 pcm_s24le -map_channel 0.1.0:0.2 -c:a:1 pcm_s24le -map_channel 0.1.0:0.3 -c:a:2 pcm_s24le -map_channel 0.1.0:0.4 -c:a:3 pcm_s24le D:\Temp\outputffmpeg_44100.mov

# FFmbc
## Audio channel mapping

    ffmbc -i input.mov -vcodec copy -acodec pcm_s16le -ac 1 -map_audio_channel 0:0:0:0:0:0 output.mov -acodec pcm_s16le -map_audio_channel 0:0:1:0:1:0 -ac 1 -newaudio

   ffmbc.exe -i Vantage4_VRT.mxf -vcodec copy -acodec pcm_s24le -ac 1 -ar 44100 -map_audio_channel 0:1:0:0:1:0 D:\Temp\output_44100.mov -acodec pcm_s24le -map_audio_channel 0:1:1:0:2:0 -ac 1 -ar 44100 -newaudio -acodec pcm_s24le -map_audio_channel 0:1:2:0:3:0 -ac 1 -ar 44100 -newaudio -acodec pcm_s24le -map_audio_channel 0:1:3:0:4:0 -ac 1 -ar 44100 -newaudio 


# BMXlib
## Rewrap AVC-I 100 to ARD-ZDF-HDF Applicatio specification
    bmxtranswrap.exe -o D:\Temp\bmxoutput_48000.mxf --ard-zdf-hdf D:\Temp\output_48000.mxf