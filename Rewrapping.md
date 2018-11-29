# FFmpeg
## Visual interlace inspection
    ffplay -vf separatefields -i OutputLabo_MXF-P2-DV-Ardendo_auto.mxf
        space = pause
        s = frame forward
## Audio channel mapping
    ffmpeg -i AvidMC_TM.mxf -vcodec copy -acodec pcm_s24le -ac 8 test.mxf
    ffmpeg -i Vantage4_VRT.mxf -map 0:0 -map 0:1 -map 0:1 -map 0:1 -map 0:1 -c:v copy -map_channel 0.1.0:0.1 -c:a:0 pcm_s24le -map_channel 0.1.0:0.2 -c:a:1 pcm_s24le -map_channel 0.1.0:0.3 -c:a:2 pcm_s24le -map_channel 0.1.0:0.4 -c:a:3 pcm_s24le D:\Temp\outputffmpeg_48000.mxf
    ffmpeg -i Vantage4_VRT.mxf -ar 44100 -map 0:0 -map 0:1 -map 0:1 -map 0:1 -map 0:1 -c:v copy -map_channel 0.1.0:0.1 -c:a:0 pcm_s24le -map_channel 0.1.0:0.2 -c:a:1 pcm_s24le -map_channel 0.1.0:0.3 -c:a:2 pcm_s24le -map_channel 0.1.0:0.4 -c:a:3 pcm_s24le D:\Temp\outputffmpeg_44100.mov

# FFmbc
## Unwrapping essence 
    ffmbc -i Input_Studio100.mov -vcodec copy -f h264 out.h264
    ffmbc -i Input_Studio100.mov -acodec copy -f s24le out1.pcm

## Wrapping essence
    ffmbc -i out.h264 out1.pcm -vcodec copy -acodec copy test.mxf

## Audio channel mapping
    ffmbc -i input.mov -vcodec copy -acodec pcm_s16le -ac 1 -map_audio_channel 0:0:0:0:0:0 output.mov -acodec pcm_s16le -map_audio_channel 0:0:1:0:1:0 -ac 1 -newaudio
    ffmbc -i Vantage4_VRT.mxf -vcodec copy -acodec pcm_s24le -ac 1 -ar 44100 -map_audio_channel 0:1:0:0:1:0 D:\Temp\output_44100.mov -acodec pcm_s24le -map_audio_channel 0:1:1:0:2:0 -ac 1 -ar 44100 -newaudio -acodec pcm_s24le -map_audio_channel 0:1:2:0:3:0 -ac 1 -ar 44100 -newaudio -acodec pcm_s24le -map_audio_channel 0:1:3:0:4:0 -ac 1 -ar 44100 -newaudio 
    ffmbc -i Input_Studio100.mov -map_audio_channel 0:1:0:0:1:0 -map_audio_channel 0:2:0:0:1:1 -map_audio_channel 0:3:0:0:1:2 -map_audio_channel 0:4:0:0:1:3 -map_audio_channel 0:5:0:0:1:4 -map_audio_channel 0:6:0:0:1:5 -map_audio_channel 0:7:0:0:1:6 -map_audio_channel 0:8:0:0:1:7 -vcodec copy -acodec pcm_s24le -ac 8 test.mxf 
    ffmbc -i AvidMC_Medway.mxf -map_audio_channel 0:1:0:0:1:0 -map_audio_channel 0:1:1:0:1:1 -map_audio_channel 0:2:0:0:1:2 -map_audio_channel 0:2:1:0:1:3 -map_audio_channel 0:3:0:0:1:4 -map_audio_channel 0:3:1:0:1:5 -map_audio_channel 0:4:0:0:1:6 -map_audio_channel 0:4:1:0:1:7 -vcodec copy -acodec pcm_s24le -ac 8 test.mxf 
    ffmbc -i AvidMC_TM.mxf -map_audio_channel 0:1:0:0:1:0 -map_audio_channel 0:2:0:0:1:1 -map_audio_channel 0:3:0:0:1:2 -map_audio_channel 0:4:0:0:1:3 -map_audio_channel 0:5:0:0:1:4 -map_audio_channel 0:6:0:0:1:5 -map_audio_channel 0:7:0:0:1:6 -map_audio_channel 0:8:0:0:1:7 -vcodec copy -acodec pcm_s24le -ac 8 test.mxf
    ffmbc -i ..\OUT_bmxlib\4535-2-001-AX_bmx.mxf -vcodec prores -profile hq -map_audio_channel 0:1:0:0:1:0 -acodec copy 4535-2-001-AX_bmx_ffmbc.mov -map_audio_channel 0:2:0:0:2:0 -acodec copy -map_audio_channel 0:3:0:0:3:0 -acodec copy -map_audio_channel 0:4:0:0:4:0 -acodec copy -newaudio -newaudio -newaudio

# BMXlib
## Rewrap AVC-I 100 to ARD-ZDF-HDF Application specification
    bmxtranswrap.exe -o D:\Temp\bmxoutput_48000.mxf --ard-zdf-hdf D:\Temp\output_48000.mxf
    bmxtranswrap.exe -p -t op1a --ard-zdf-hdf -o BMX_ffmbc_AvidMC_TM.mxf ffmbc_AvidMC_TM.mxf