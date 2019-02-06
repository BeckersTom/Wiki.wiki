# Using Windows paths in ffmpeg batch commands
## Input/Output files
    ffmpeg -i "E:\\test.mov" "E:\\test.mp4"
        
## Referencing files in filters
    ffmpeg.exe -report -y -i "E:\\test.mov" -vf "split=2[a][b];movie='D\:\\MediaLibTools\\wavelimits_10_1024x512.png'[wavelimits];[a]signalstats,scale=width=iw/2:-1,pad=height=1140:width=1894:color=0x222222,drawtext=fontfile='D\:\\MediaLibTools\\arial.ttf':x=200:y=1060:fontsize=16:fontcolor=0xffffff:textfile='D\:\\MediaLibTools\\signalstatyuv_drawtext.txt'[canvas];[b]waveform=components=7:display=overlay:envelope=peak+instant,scale=width=iw/2:-1[wave];[wave][wavelimits]overlay[waveform];[canvas][waveform]overlay=0:541" "E:\\test_mov_analysis.mp4"