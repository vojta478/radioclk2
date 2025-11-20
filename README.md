# modded radioclk2
Software for radio clock receivers to be used with NTP servers (or anything reading SHM).

Forked by Vojtěch Trunda <vojtech.trunda@vojtat.cz> to make updates to aging GPIO support.

For more see *README.orig*.

## Compilation and installation
- Install libgpiod-dev.
```bash
  sudo apt install libgpiod-dev
```

- Configure, make and install binary
```bash
  ./configure
  make
  sudo make install
```

- By default, radioclkd2 is installed to /usr/local/sbin/

## Usage
If you run the binary with no parameters, you will get a help screen with all possible options.
The GPIO support is in the *README.gpio* file.

You can receive the SHM output using an NTP server such as chrony or ntpd.
SHM key is configurable in *shm.h*.
The default is SHM 4 (not to interfere with gpsd when using it as a primary time source).

Chrony config line example: ```refclock SHM 4 delay 0.0 refid DCF```

## Quick hardware guide
[Hardware overview and DFC77 explanation](https://wolles-elektronikkiste.de/en/dcf77-radio-controlled-clock)

### Tips for RC8000
Enable the module output by bridging GND and PON contacts.
Make sure to provide enough current using external 5V to 3V3 regulator, internal Raspberry Pi one didn't work for me.

## Development guide

- Add include paths to your editor
```
  ${workspaceFolder}/**
  /usr/include/**
  /usr/local/include/**
  /usr/include/linux
  /usr/include/c++/11
  /usr/include/x86_64-linux-gnu
```

- Define *ENABLE_GPIO* to *1*

### For messing with autoconf
- Install autoconf
```bash
  sudo apt install autoconf
```
- After the change, regenerate configure script
```bash
  autoreconf -fi
```
