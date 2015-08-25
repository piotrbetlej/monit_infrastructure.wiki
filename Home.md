Problem running audio stream - vlc must be run twice to get alsa device.

Monit shall kill vlc, but killall needs application name. Vlc is running video stream successfully so prevent killing this instance : Symlink vlc to vlca and vlcv to see those names in ps -A.

Use vlc:// quit opion in vlc command line to exit vlc on device opening error.