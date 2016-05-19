#### Why I only see one backend in the system tray?

The system tray checks if you have installed either `ffmpeg` or `avconv` in your `PATH`. If they are not found, the system tray does not show them.

#### Why in Mac OS X am I always asked to allow the incoming connection?

This is because my application is not signed. Therefore you have to add an
exception to avoid allowing the incoming connections when using it. To do so,
please refer to **Allowing specific applications** in
[https://support.apple.com/en-us/HT201642](https://support.apple.com/en-us/HT201642).
