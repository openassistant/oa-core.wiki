# General

# macOS

Prerequisite: [Homebrew](https://brew.sh)

## Basic System Dependencies

_Install Python3_: `brew install python`

_Install Python3 Dependencies_: `pip3 install ${PYTHON_PKGS}`

## Open Assistant Modules

Audio Support (gstreamer): `brew install gst-python --with-python --without-python@2`

**Older versions of Homebrew require** `--with-python3 --without-python`, check your version's formula options.

_Support for autoaudiosrc_: `brew install gst-plugins-good`

Speech Recognition (Sphinx):

_Build tools_: `brew install autoconf libtool automake swig`

sphinxbase

`git clone https://github.com/cmusphinx/sphinxbase.git`
`./autogen.sh && make install`

pocketsphinx

`git clone https://github.com/cmusphinx/pocketsphinx.git`
`./autogen.sh && make install`

# Windows

## Basic System Dependencies

_Install Python3_: https://www.python.org/downloads/windows/

_Install Python3 Dependencies_: `pip3 install ${PYTHON_PKGS}`

## Open Assistant Modules
  
 `pip3 install pywin32 keyboard sounddevice playsound requests pyttsx3 pocketsphinx psutil feedparser python-forecastio numpy`