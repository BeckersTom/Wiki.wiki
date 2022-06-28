# FrameRateConversion
## -r _fps_ option
Duplicate or drop input frames to achieve constant output frame rate fps.

    ffmpeg -i <input_file> -c:a xxxxxx -c:v xxxxxx -r 50 <output_file>

## -fps _fps_ option
Convert the video to specified constant frame rate by duplicating or dropping frames as necessary.

    ffmpeg -i <input_file> -c:a xxxxxx -c:v xxxxxx -fps 50 <output_file>

## framerate=fps=_fps_ filter
Change the frame rate by interpolating new video output frames from the source frames.
This filter is not designed to function correctly with interlaced media. If you wish to change the frame rate of interlaced media then you are required to deinterlace before this filter and re-interlace after this filter.

    ffmpeg -i <input_file> -c:a xxxxxx -c:v xxxxxx -vf framerate=fps=50 <output_file>

## minterpolate=fps=_fps_ filter
Convert the video to specified frame rate using motion interpolation.

    ffmpeg -i <input_file> -c:a xxxxxx -c:v xxxxxx -vf minterpolate=fps=50 <output_file>
