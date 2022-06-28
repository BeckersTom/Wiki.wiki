# FrameRateConversion
## -r _fps_ option
duplicate or drop input frames to achieve constant output frame rate fps.

    ffmpeg -i <input_file> -c:a xxxxxx -c:v xxxxxx -r 50 <output_file>