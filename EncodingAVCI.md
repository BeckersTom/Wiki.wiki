# Encoding AVC-I

[Open Source DPP creation](http://obe.tv/about-us/obe-blog/item/1-oss-dpp-creation)

    x264.exe input.file --colorprim "bt709" --transfer "bt709" --colormatrix "bt709" --tune psnr --fps 25/1 --interlaced --force-cfr --avcintra-class 100 --output-csp i422 -o out.h264

[EVS compatible AVC Intra 100](https://ffmpeg.org/pipermail/ffmpeg-user/2017-January/035022.html)

    ffmpeg10bit -i xdcam50.mxf -map 0 -c:v libx264 -r 25 -g 1 -pix_fmt yuv422p10le -vb 100M -flags +ildct+ilme -tune psnr -x264opts avcintra-class=100 -x264opts colorprim=bt709 -x264opts transfer=bt709 -x264opts colormatrix=bt709 -x264opts tune=psnr -x264opts interlaced=1 -x264opts force-cfr=1 -x264opts fps=25/1 -vf "setfield=1" -c:a copy -f mxf avci100.mxf

[Does FFmpeg support AVC-Intra (and/or x264) with 10bit bitdepth? (yuv422p10le)](http://www.ffmpeg-archive.org/Does-FFmpeg-support-AVC-Intra-and-or-x264-with-10bit-bitdepth-yuv422p10le-td4671019.html)

    ffmpegnew -i I:\AVC-INTRA\00000_ffvhuff.avi -vcodec libx264 -g 1 -pix_fmt yuv422p10le -vb 100M -x264opts avcintra-class=100 -x264opts colorprim=bt709 -x264opts transfer=bt709 -x264opts colormatrix=bt709 -threads 8 -vf "setfield=1" I:\AVC-INTRA\00000_ffvhuff.mxf 

