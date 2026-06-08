Setting up virtual audio devices for DAX operation in Linux is a bit of a double-edged sword. On one hand, most Linux distributions have the functionality built in, so there's no need for extra software like Windows and macOS. On the other hand, configuring virtual audio devices on Linux can be very confusing and difficult. Since most modern Linux distributions use [PipeWire](https://pipewire.org) by default, we can provide a baseline config that should get you operating with DAX.

## Before Starting

This configuration is needed on any Linux computer where you are using the SolidSDR web interface. You do _not_ need to do this on the machine that's running `solid-sdr-server` unless you are also going to be using the web interface on the same machine.

This guide is intended for people who are using PipeWire, which should be on most modern distributions. Firefox is typically the default browser these days, and it should work OK in most cases, but I have noticed that it has some problems in some distributions when trying to work with DAX (errors about sample rate), so Chromium-based browsers (Chromium, Google Chrome, Brave, etc) are generally preferred.

## Install the Config

There's not actually any software we need to install, it's just a configuration file. We have a script to simplify this. At a terminal, just run:

```sh
curl -fsSL https://raw.githubusercontent.com/daveisadork/solid-sdr/main/scripts/install-pipewire-dax.sh | bash
```

All the script does is download the config file to the correct location and restart a few services so the change gets picked up. Once it's finished, restart your browser and any apps that are using audio (WSJT-X, FreeDV, etc) so they pick up the changes.

## Setting up SolidSDR

In SolidSDR, open the DAX Settings dialog by clicking the gear icon in the lower right and choosing "DAX Settings." 