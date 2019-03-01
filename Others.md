# XDCamHD 50 Encoding
    ffmpeg -i <input_file> -pix_fmt yuv422p -vcodec mpeg2video -flags +ildct+ilme -top 1 -dc 10 -flags2 +ivlc+non_linear_q -qmin 1 -lmin '1*QP2LAMBDA' -vtag xd5c -rc_max_vbv_use 1 -rc_min_vbv_use 1 -b 50000k -minrate 50000k -maxrate 50000k -bufsize 36408333 -bf 2 -aspect 16:9 -acodec pcm_s16be -f mov output.mov -newaudio

# DNxHD Encoding
    ffmpeg -i <input_file> -vcodec dnxhd -b <bitrate> -an output.mov

| Project Format | Resolution | Frame Size  | Bits |  FPS   | bitrate   |
|:--------------:|:----------:|:-----------:|:----:|:------:|:---------:|
| 1080i / 59.94  | DNxHD 220  | 1920 x 1080 | 8    | 29.97  | 220Mb     |
| 1080i / 59.94  | DNxHD 145  | 1920 x 1080 | 8    | 29.97  | 145Mb     |
| 1080i / 50     | DNxHD 185  | 1920 x 1080 | 8    | 25     | 185Mb     |
| 1080i / 50     | DNxHD 120  | 1920 x 1080 | 8    | 25     | 120Mb     |
| 1080p / 25     | DNxHD 185  | 1920 x 1080 | 8    | 25     | 185Mb     |
| 1080p / 25     | DNxHD 120  | 1920 x 1080 | 8    | 25     | 120Mb     |
| 1080p / 25     | DNxHD 36   | 1920 x 1080 | 8    | 25     | 36Mb      |
| 1080p / 24     | DNxHD 175  | 1920 x 1080 | 8    | 24     | 175Mb     |
| 1080p / 24     | DNxHD 115  | 1920 x 1080 | 8    | 24     | 115Mb     |
| 1080p / 24     | DNxHD 36   | 1920 x 1080 | 8    | 24     | 36Mb      |
| 1080p / 23.976 | DNxHD 175  | 1920 x 1080 | 8    | 23.976 | 175Mb     |
| 1080p / 23.976 | DNxHD 115  | 1920 x 1080 | 8    | 23.976 | 115Mb     |
| 1080p / 23.976 | DNxHD 36   | 1920 x 1080 | 8    | 23.976 | 36Mb      |
| 1080p / 29.7   | DNxHD 45   | 1920 x 1080 | 8    | 29.97  | 45Mb      |
| 720p / 59.94   | DNxHD 220  | 1280x720    | 8    | 59.94  | 220Mb     |
| 720p / 59.94   | DNxHD 145  | 1280x720    | 8    | 59.94  | 145Mb     |
| 720p / 50      | DNxHD 175  | 1280x720    | 8    | 50     | 175Mb     |
| 720p / 50      | DNxHD 115  | 1280x720    | 8    | 50     | 115Mb     |
| 720p / 23.976  | DNxHD 90   | 1280x720    | 8    | 23.976 | 90Mb      |
| 720p / 23.976  | DNxHD 60   | 1280x720    | 8    | 23.976 | 60Mb      |

Add the following option for interlaced modes : -flags +ildct

Add the following option for best quality mode ( very slow ! ) : -mbd rd

# MPEG-2 I-frame only Highest Quality Encoding

    ffmpeg -i <input_file> -vcodec mpeg2video -qscale 1 -qmin 1 -intra -an output.m2v

# MPEG-2 Long GOP Encoding

    ffmpeg -i <input_file> -vcodec mpeg2video -b <video_bitrate> -g <gop_size> -bf 2 -b_strategy 1 -acodec mp2 -ab <audio_bitrate> -f vob output.mpg

# H.264 Long GOP Encoding
## 1-pass encoding:

    ffmpeg -i <input_file> -vcodec libx264 -b <video_bitrate> -g <gop_size> -bf 3 -b_strategy 1 -coder 1 -qmin 10 -qmax 51 -sc_threshold 40 -flags +loop -cmp +chroma -me_range 16 -me_method hex -subq 5 -i_qfactor 0.71 -qcomp 0.6 -qdiff 4 -directpred 1 -flags2 +fastpskip -dts_delta_threshold 1 -acodec libfaac -ab <audio_bitrate> output.mp4

## 2-pass encoding:

    ffmpeg -y -i <input_file> -pass 1 -vcodec libx264 -b <video_bitrate> -g <gop_size> -bf 3 -refs 6 -b_strategy 1 -coder 1 -qmin 10 -qmax 51 -sc_threshold 40 -flags +loop -cmp +chroma -me_range 16 -me_method umh -subq 7 -i_qfactor 0.71 -qcomp 0.6 -qdiff 4 -directpred 3 -flags2 +dct8x8+wpred+bpyramid+mixed_refs -trellis 1 -partitions +parti8x8+parti4x4+partp8x8+partp4x4+partb8x8 -acodec libfaac -ab <audio_bitrate> output.mp4
    ffmpeg -y -i <input_file> -pass 2 -vcodec libx264 -b <video_bitrate> -g <gop_size> -bf 3 -refs 6 -b_strategy 1 -coder 1 -qmin 10 -qmax 51 -sc_threshold 40 -flags +loop -cmp +chroma -me_range 16 -me_method umh -subq 7 -i_qfactor 0.71 -qcomp 0.6 -qdiff 4 -directpred 3 -flags2 +dct8x8+wpred+bpyramid+mixed_refs -trellis 1 -partitions +parti8x8+parti4x4+partp8x8+partp4x4+partb8x8 -acodec libfaac -ab <audio_bitrate> output.mp4

## Temporary H264 encoding for transport to Arvato 

    ffmpeg -i Bron.mxf -brand mp42 -map 0:0 -map 0:1 -map 0:2 -map 0:3 -map 0:4 -map 0:5 -map 0:6 -map 0:7 -map 0:8 -pix_fmt yuv420p -vcodec libx264 -preset medium -crf 23 -profile:v high -level 4.1 -aspect 16:9 -flags +ildct+ilme -refs 2 -x264opts b-pyramid=0 -x264opts weightp=0:tff=1 -preset medium -r 25 -vsync 1 -async 1 -acodec libfdk_aac -b:a 128k test_fdkaac.mp4

# Lossless encoding (FFVHuff)

## No audio, no padding
    ffmpeg -i test.avi -c:v ffvhuff test.mov

# Cool stuff

## Visualize motionvectors
    ffplay -flags2 +export_mvs WP00139572_depot.mp4 -vf codecview=mv=pf+bf+bb