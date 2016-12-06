# Installation
1. Install `xvfb`: `sudo apt-get install xvfb`

1. Download [chromedriver](https://sites.google.com/a/chromium.org/chromedriver/getting-started) and install it in a `$PATH` directory

1. Install python packages
```
sudo pip install xvfbwrapper
sudo pip install selenium
```


```
Xvfb :100 -screen 0 800x600x24 &
DISPLAY=:100 firefox bing.it
ffmpeg -f x11grab -s 800x600 -r 30 -i :100 -an -q 10 -f mjpeg - | nc -lp 5000
nc localhost 1234 | ffplay -

ffmpeg -f x11grab -s 800x600 -r 30 -i :100 -an -q 10 -f mjpegudp://localhost:1234
```