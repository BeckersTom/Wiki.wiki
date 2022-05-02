# Attempts at encoding AVC-I
DISCLAIMER: None of the encode attempts below are guaranteed to encode an AVC-Intra file in the same way Panasonic would encode them...

DISCLAIMER: None of the encode attempts below are guaranteed to produce video files that are interoperable with any video system/video player/video transcoder...
 
[Open Source IRT MXF Creation](http://obe.tv/about-us/obe-blog/item/20-open-source-irt-mxf-creation)

    1080i : 
    x264.exe input.file --colorprim "bt709" --transfer "bt709" --colormatrix "bt709" --tune psnr --fps 25/1 --interlaced --force-cfr --avcintra-class 100 --output-csp i422 -o out.h264
    raw2bmx.exe -y 09:58:00:00 -t op1a --afd 8 --ard-zdf-hdf -o out.mxf --avci100_1080i out.h264 --wave in.wav --wave in.wav --wave in.wav --wave in.wav
    720p : 
    x264.exe input.file --colorprim "bt709" --transfer "bt709" --colormatrix "bt709" --tune psnr --fps 50/1 --interlaced --force-cfr --avcintra-class 100 --output-csp i422 -o out.h264
    raw2bmx.exe -y 09:58:00:00 -t op1a --afd 8 --ard-zdf-hdf -o out.mxf --avci100_720p  out.h264 --wave in.wav --wave in.wav --wave in.wav --wave in.wav
[Open Source DPP creation](http://obe.tv/about-us/obe-blog/item/1-oss-dpp-creation)

    x264.exe input.file --colorprim "bt709" --transfer "bt709" --colormatrix "bt709" --tune psnr --fps 25/1 --interlaced --force-cfr --avcintra-class 100 --output-csp i422 -o out.h264
    raw2bmx.exe -y 09:58:00:00 -t as11op1a -o out.mxf --avci100_1080i out.h264 --wave in.wav --wave in.wav
[EVS compatible AVC Intra 100](https://ffmpeg.org/pipermail/ffmpeg-user/2017-January/035022.html)

    ffmpeg10bit -i xdcam50.mxf -map 0 -c:v libx264 -r 25 -g 1 -pix_fmt yuv422p10le -vb 100M -flags +ildct+ilme -tune psnr -x264opts avcintra-class=100 -x264opts colorprim=bt709 -x264opts transfer=bt709 -x264opts colormatrix=bt709 -x264opts tune=psnr -x264opts interlaced=1 -x264opts force-cfr=1 -x264opts fps=25/1 -vf "setfield=1" -c:a copy -f mxf avci100.mxf
[Does FFmpeg support AVC-Intra (and/or x264) with 10bit bitdepth? (yuv422p10le)](http://www.ffmpeg-archive.org/Does-FFmpeg-support-AVC-Intra-and-or-x264-with-10bit-bitdepth-yuv422p10le-td4671019.html)

    ffmpegnew -i I:\AVC-INTRA\00000_ffvhuff.avi -vcodec libx264 -g 1 -pix_fmt yuv422p10le -vb 100M -x264opts avcintra-class=100 -x264opts colorprim=bt709 -x264opts transfer=bt709 -x264opts colormatrix=bt709 -threads 8 -vf "setfield=1" I:\AVC-INTRA\00000_ffvhuff.mxf 

### Best attempt so far (but not identical, not even guaranteed to work)

    ffmpeg.exe  -analyzeduration 33554432  -i test3.mxf -f lavfi -i aevalsrc=0 -f lavfi -i color=color=black:size=1920x1080 -shortest -map_metadata -1  -map 0:0  -filter_complex "[0:1]pan=1|c0=c0[a1],[0:1]pan=1|c0=c1[a2],[a1][a2]amerge=2[astr1]" -map "[astr1]"  -c:a pcm_s24le -ar 48000  -vf copy,colorspace=fast=1:all=bt709:format=yuv422p10:ispace=bt709:itrc=bt709:iprimaries=bt709,fps=25,setfield=tff,setdar=dar=16/9,setsar=sar=1 -timecode 00:00:00:00 -tune psnr -field_order tt -top 1 -flags +ildct+ilme  -c:v libx264 -r 25 -pix_fmt yuv422p10 -aspect 16:9 -color_range pc -color_primaries 1 -color_trc 1 -colorspace 1 -chroma_sample_location topleft -signal_standard 4   -x264opts videoformat=component:nal-hrd=cbr:overscan=crop:avcintra-class=100:interlaced:tff -max_muxing_queue_size 125 -metadata creation_time=now -y output.mxf

