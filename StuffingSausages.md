# Stuffing Sausages
## Identical video parameters
Concatenating different videos with identical parameters using rewrapping 

    ffmpeg -i <input_file> -pix_fmt yuv420p output_DVCAM.dv
    ffmpeg -i <input_file> -pix_fmt yuv411p output_DVCPRO25.dv
    ffmpeg -i <input_file> -pix_fmt yuv422p output_DVCPRO50.dv
## Different video parameters
This is more difficult
## Different audio layouts
This is very tricky