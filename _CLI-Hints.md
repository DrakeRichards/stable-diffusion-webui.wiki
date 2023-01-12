resize images to square with padding
> mogrify -resize 512x512 -background "rgba(0,0,0,0)" -gravity center -extent 512x512 -format jpg -path output/ *

convert png to jpg
> mogrify -format jpg -quality 80 *.jfif

rename to five characters only
> rename 's/^(.{5}).*(\..*)$/$1$2/' *

create movie from sequence
> ffmpeg -hide_banner -y -framerate 1.0 -i intermediate/%5d.jpg -r 30 -vcodec libx264 -preset medium -crf 23 -movflags +faststart 'animation/none.mp4'
> ffmpeg -hide_banner -y -framerate 1.0 -i intermediate/%5d.jpg -r 30 -vcodec libx264 -preset medium -crf 23 -vf minterpolate=mi_mode=blend,fifo -movflags +faststart 'animation/blend.mp4'
> ffmpeg -hide_banner -y -framerate 1.0 -i intermediate/%5d.jpg -r 30 -vcodec libx264 -preset medium -crf 23 -vf minterpolate=mi_mode=mci,fifo -movflags +faststart 'animation/mci.mp4'

extract keyframes on scene change
> ffmpeg -hide_banner -y -i input.mp4 -filter:v "select='gt(scene,0.015)',metadata=print" -vsync vfr img%05d.jpg
