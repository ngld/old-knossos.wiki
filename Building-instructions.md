# General instructions

If you run into problems while following these directions, please [report it](https://github.com/ngld/knossos/issues/new).
*Detailed instructions for [Linux](#linux), [Windows](#windows) and [macOS](#macos) are further down.*

You need
* Python (either > 2.7 or > 3.2)
* libSDL2
* OpenAL (either OpenAL Soft or Creative's OpenAL32.dll)
* 7-Zip

And these Python modules: PyQt5, six, requests, semantic_version<br>
If you install the raven module, Knossos will also be able to automatically report errors.

Once you have everything setup, run `python waf configure` in the base directory. If it completes successfully, you can use `python waf run` to compile and run Knossos.

# Linux

* You need to install the dependencies first. **Please add your distribution, if it isn't on this list.**
  * ArchLinux: `pacman -S --needed python python-{pyqt5,six,requests,raven} sdl2 openal p7zip qt5-webchannel qt5-webengine` and the [python-semantic-version](https://aur.archlinux.org/packages/python-semantic-version/) package from the AUR
* If you haven't done so already, download the source code: `git clone https://github.com/ngld/knossos.git`
* Run `python ./waf configure` to check the dependencies. If this reports any errors, you have to correct them before continuing.
* Finally run `python ./waf run` to compile & run Knossos.

# Windows

* Install [Python](https://www.python.org/downloads/windows/)
* Download the dependencies ([support.7z](https://dev.tproxy.de/knossos/support.7z)) and extract them into `tools/win/support` **or** download them manually and place `SDL2.dll, OpenAL.dll, 7z.exe, 7z.dll, lrelease.exe, lupdate.exe, rcc.exe` (the last three are part of Qt) in the same folder.
* Open a cmd shell in the source code directory and run the following commands:
  ```
  # Update pip since the Python installer doesn't always install the most recent version
  py -mpip install -U pip
  # Install the remaining dependencies
  py -mpip install PyQt5 six requests semantic_version raven comtypes

  py waf configure --qtbin=tools\win\support
  py waf run
  ```
* You should now have a running instance of Knossos. To compile and run it again, you'll have to run `py waf run` again.

# macOS

*These instructions should work but I haven't tested them (yet).*

* Install [Homebrew](https://brew.sh)
* Run the following commands:
  ```
  # Install a recent python version and all non-python dependencies
  brew install python3 pyqt5 sdl2 p7zip
  # Install the python dependencies
  pip3 install six requests raven

  python3 ./waf configure
  python3 ./waf run
  ```
* You should now have a running instance of Knossos. To compile and run it again, you'll have to run `python3 ./waf run` again.
