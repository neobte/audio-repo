El problema era la organización del contenedor M4A.

ffprobe -v trace salida.m4a 2>&1 | grep -E "type:'(ftyp|moov|mdat)'"
[ ftyp ][ mdat ][ moov ]

Paso de anterior a

ffmpeg -i malo.m4a -c copy -movflags +faststart malo_fixed.m4a
[ ftyp ][ moov ][ mdat ]

