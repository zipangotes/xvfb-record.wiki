# Installation
1. Install `xvfb`: `sudo apt-get install xvfb`

1. Download [chromedriver](https://sites.google.com/a/chromium.org/chromedriver/getting-started) and install it in a `$PATH` directory

1. Install python packages
```
sudo pip install xvfbwrapper
sudo pip install selenium
```

# How To Run

```
python login.py -s netflix -u username -p password -i 1337

-s or --site : Currently accepts netflix and hulu
-u or --username : Username to use
-p or --password : Password to use
-i or --video_id : Video ID to load
```

```
Xvfb :100 -screen 0 800x600x24 &
DISPLAY=:100 firefox bing.it
ffmpeg -f x11grab -s 800x600 -r 30 -i :100 -an -q 10 -f mjpeg - | nc -lp 5000
nc localhost 1234 | ffplay -

ffmpeg -f x11grab -s 800x600 -r 30 -i :100 -an -q 10 -f mjpegudp://localhost:1234
```
```
ffmpeg -f x11grab -s 800x600 -r 30 -i :210 -an -q 10 -f mjpeg - |ffplay -
test.py
```
```
login.py 
```
```
/usr/bin/ffmpeg         -f x11grab -s 1280x720 -i :1 -r 10 -f lavfi -i anullsrc -deinterlace         -vcodec libx264 -preset veryfast -maxrate 1984k -bufsize 3968k -s 1280x720         -vf "format=yuv420p" -g 20 -strict -2 -c:a aac -b:a 128k -ar 44100         -f flv rtmp://live.twitch.tv/app/live_141141526_JDoBmm2FeofwQpmfNUZ53ZE9HHeggG

```