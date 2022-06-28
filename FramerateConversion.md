# FrameRateConversion
## 
ffmpeg -i "bbb_sunflower_1080p_60fps.mp4" -map 0 -map -0:s? -c:a pcm_s24le -c:v prores_ks -profile:v 2 -vendor adb0 -pix_fmt yuv422p10le -r 50 "bbb_sunflower_1080p_60fps_r25.mov"