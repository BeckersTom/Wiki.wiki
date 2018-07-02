# Playing with DV25, D10, AVC-I
## DV25
### Encoding

    ffmpeg -i <input_file> -pix_fmt yuv420p output_DVCAM.dv
    ffmpeg -i <input_file> -pix_fmt yuv411p output_DVCPRO25.dv
    ffmpeg -i <input_file> -pix_fmt yuv422p output_DVCPRO50.dv
## D10
### Encoding

    ffmpeg -i <input_file> -vcodec mpeg2video -r 25 -pix_fmt yuv422p -minrate 50000k -maxrate 50000k -b 50000k -intra -flags +ildct+low_delay -dc 10 -flags2 +ivlc+non_linear_q -ps 1 -qmin 1 -qmax 3 -top 1 -bufsize 2000000 -rc_init_occupancy 2000000 -rc_buf_aggressivity 0.25 -an output.m2v

| Bitrate | minrate<br/>maxrate<br/>b | bufsize<br/>rc_init_occupancy |
|:-------:|:-------:|:-------:|
| 30 Mbps | 30000k  | 1200000 |
| 40 Mbps | 40000k  | 1600000 |
| 50 Mbps | 50000k  | 2000000 |

Add the -padtop 32 option if you want to produce a 720x608 D10 image size from a 720x576 source

## AVC-I

## References
[FFmpeg Howto](http://media.iguane.org/pierbou/DOC/FFmpeg-Howto_formatsPRO.pdf)