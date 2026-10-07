Welcome to the CUE4Parse-Python wiki!

* Complete replacement for [CUE4Parse.CLI](https://github.com/joric/CUE4Parse.CLI/wiki) in Python, fully scriptable, and cross-platform, with its own binary executable.
* Piggybacks off the native DLLs of the flagship product ([CUE4Parse](https://github.com/FabianFG/CUE4Parse)), doesn't implement low-level stuff.

## Installation

Use `pip install cue4parse` to install, `pip show --files cue4parse` to show binary path. Run `cue4parse` binary for CLI. 

* PyPi project page: https://pypi.org/project/cue4parse/
* CLI code (big example): https://github.com/joric/CUE4Parse-Python/blob/main/src/cue4parse/cli.py
* Scripting example: https://github.com/joric/CUE4Parse-Python/blob/main/src/cue4parse/example.py

First run pulls DLLs to `%LOCALAPPDATA%/cue4parse/libs`. You may delete this directory to update libraries on the next run.

## Disclaimer

I didn't like the idea of installing libraries on `pip install` because it requires packing libraries with every wheel (there is no post-install hook), that's about 20-50 megs per each version. So it downloads and installs libraries on first run, either from FModel CDN or builds from CUE4Parse repository. You can update current CUE4Parse version by deleting the libraries in `%LOCALAPPDATA%/cue4parse/libs` (`~/.local/share/cue4parse/libs` on Linux) or with `cue4parse --update [--from-git]`.

## Development
* You can install it locally with `pip install -e . --force` in the repository root. From then you can just run and debug `cli.py` and all the other files locally. Run `setup.bat` or `setup.sh` to get dlls.
* The PyPi distro publishes automatically on toml version change in commit, using trusted publishing in the project settings.
* Use `from cue4parse import *` for scripting, you will have all the headers and classes, see `example.py`.
* CLI tool is also extendable with `import cue4parse.cli as cli`.
