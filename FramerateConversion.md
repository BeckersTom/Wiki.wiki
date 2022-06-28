# FrameRateConversion
## -r _fps_ option
Duplicate or drop input frames to achieve constant output frame rate fps.

    ffmpeg -i <input_file> -c:a xxxxxx -c:v xxxxxx -r 50 <output_file>

## -fps _fps_ option

    ffmpeg -i <input_file> -c:a xxxxxx -c:v xxxxxx -fps 50 <output_file>

## framerate=fps=_fps_ filter

    ffmpeg -i <input_file> -c:a xxxxxx -c:v xxxxxx -vf framerate=fps=50 <output_file>

## minterpolate=fps=_fps_ filter

    ffmpeg -i <input_file> -c:a xxxxxx -c:v xxxxxx -vf minterpolate=fps=50 <output_file>
