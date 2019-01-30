# Testvideos
## Standard testvideos
    ffmpeg -f lavfi -i testsrc=rate=25:duration=10.0:size=1280x720 testsrc.mp4
                       yuvtestsrc
                       smptebars
                       smptehdbars
    ffmpeg -f lavfi -i allyuv=rate=25:duration=10.0 allyuv.mp4
    (10bit output) ffmpeg -f lavfi -i smptehdbars=rate=25:duration=10.0:size=1920x1080 -c:v libx264 -profile:v high422 -crf 20 -pix_fmt yuv422p10le test.mp4

## Custom made testvideos
    ffmpeg -f lavfi -i nullsrc=rate=25:duration=10.0:size=720x576 -vf geq='0:128+127*sin(T):128+127*sin(T)' test.dv
    