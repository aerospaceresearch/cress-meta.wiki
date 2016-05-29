## disable screen blank

https://www.raspberrypi.org/forums/viewtopic.php?t=57552

change two settings in /etc/kbd/config 
```
BLANK_TIME=0
POWERDOWN_TIME=0
```

## install fswebcam and fbi

```
sudo apt-get update
sudo apt-get install fswebcam fbi vim
```

## save image

```
fswebcam --no-banner --rotate 180 -r 1280x720 foo.png
```

## display image on tty1

```
sudo fbi -a -1 --vt 1 -noverbose foo.png
```

## run everything in screen

script src: http://stackoverflow.com/questions/28327847/using-fswebcam-and-fbi-to-display-images

```
#!/bin/bash
if [ -t 0 ]; then stty -echo -icanon -icrnl time 0 min 0; fi

keypress=''
while [ "x$keypress" = "x" ]; do

    fswebcam --no-banner --rotate 180 -r 1280x720 foo.png
    sudo pkill fbi

    SIZE=$(du -sb foo.png | awk '{ print $1 }')
    if ((SIZE>70000)) ; then 
        sudo fbi -a -1 --vt 1 -noverbose foo.png >/dev/null 2>&1
        cp foo.png images/`date +"%s"`.png
    fi

    sleep 0.1
    keypress="`cat -v`"
done

if [ -t 0 ]; then stty sane; fi
exit 0
```

