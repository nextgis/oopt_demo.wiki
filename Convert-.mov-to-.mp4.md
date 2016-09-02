```bash
find ./data -type f -name 1.mov -exec \
bash -c 'ffmpeg -i {}  \
     -acodec aac \
     -strict experimental \
     -ac 2 -ab 128k \
     -vcodec libx264 \
     -preset slow \
     -f mp4 \
     -crf 22 \
     -s 640x360 \
     $(dirname {})/video_1.mp4' \;
```