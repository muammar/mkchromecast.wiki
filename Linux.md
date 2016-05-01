Pulseaudio sink in Linux
========================

To use **mkchromecast** you need to get into the cloned **mkchromecast**
directory and execute:

```
python mkchromecast.py
```

This will cast to the first Google cast device in the list found. Then, you
need to open `pavucontrol` and select the `sink` called `mkchromecast` as seen
in the gif below:

![Example of using mkchromecast](https://raw.githubusercontent.com/muammar/mkchromecast/master/images/mkchromecast_linux.gif)

After that, you are good to go.
