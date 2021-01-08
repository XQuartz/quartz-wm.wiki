## About ##

quartz-wm is the window manager used by XQuartz to bring an OS X-like experience to X11 applications.  It makes use of the AppleWM X11 protocol extension to have libXplugin within XQuartz render window decoration on its behalf and handles basic window manager functionality as described by the [ICCM](http://tronche.com/gui/x/icccm).

quartz-wm is now hosted in the freedesktop.org gitlab instance at [https://gitlab.freedesktop.org/xorg/app/quartz-wm](https://gitlab.freedesktop.org/xorg/app/quartz-wm)

## OSS ##

quartz-wm was release by Apple under the terms of the [Apple Public Source License Version 2](http://www.opensource.apple.com/license/apsl) in December 2011 including git history covering recent changes.  A small portion of quartz-wm has been released binary-only for use by older OS versions.  The functionality provided by this binary has been merged into libXplugin on newer versions of OS X.

## Source Releases ##

 * [quartz-wm-1.3.1](http://xquartz.macosforge.org/downloads/src/quartz-wm-1.3.1.tar.bz2)
 * [quartz-wm-1.3.0](http://xquartz.macosforge.org/downloads/src/quartz-wm-1.3.0.tar.bz2)
 * [quartz-wm-1.2.99.902 (1.3.0 RC2)](http://xquartz.macosforge.org/downloads/src/quartz-wm-1.2.99.902.tar.bz2)
 * [quartz-wm-1.2.99.901 (1.3.0 RC1)](http://xquartz.macosforge.org/downloads/src/quartz-wm-1.2.99.901.tar.bz2)
 * [quartz-wm-1.2.2](http://xquartz.macosforge.org/downloads/src/quartz-wm-1.2.2.tar.bz2)
 * [quartz-wm-1.2.1](http://xquartz.macosforge.org/downloads/src/quartz-wm-1.2.1.tar.bz2)
 * [quartz-wm-1.2.0](http://xquartz.macosforge.org/downloads/src/quartz-wm-1.2.0.tar.bz2)
 * [quartz-wm-1.1.4](http://xquartz.macosforge.org/downloads/src/quartz-wm-1.1.4.tar.bz2)
 * [quartz-wm-1.1.3](http://xquartz.macosforge.org/downloads/src/quartz-wm-1.1.3.tar.bz2)

## Repository ##

You can check out and build the latest sources with:
<pre>
git clone git@gitlab.freedesktop.org:xorg/app/quartz-wm.git
cd quartz-wm
ACLOCAL="aclocal -I /opt/X11/share/aclocal" autoreconf -fvi
PKG_CONFIG_PATH=/opt/X11/share/pkgconfig:/opt/X11/lib/pkgconfig ./configure --prefix=/opt/X11
make
</pre>
