Welcome to the CUE4Parse-Python wiki!

* Complete replacement for [CUE4Parse.CLI](https://github.com/joric/CUE4Parse.CLI/wiki) in Python, fully scriptable, cross-platform and doesn't need building.
* Piggybacks off the native DLLs of the flagship product ([CUE4Parse](https://github.com/FabianFG/CUE4Parse)), doesn't implement low-level stuff.

## Installation

Use `pip install cue4parse` to install. Run `cue4parse` for CLI. First run downloads DLLs to `%LOCALAPPDATA%/cue4parse/libs`.

* PyPi project page: https://pypi.org/project/cue4parse/
* Example usage: https://github.com/joric/CUE4Parse-Python/blob/main/src/cue4parse/example.py
* CLI code (bigger example): https://github.com/joric/CUE4Parse-Python/blob/main/src/cue4parse/cli.py

Use `pip install cue4parse` to install `cue4parse.exe`, use `pip show cue4parse` tho show installed paths.

Use `cue4parse.exe --reinstall` to re-download DLLs, use optional `--rebuild` option to rebuild DLLs from source.

## Development

* You can install it locally with `pip install -e . --force` in the repository root.
* From then you can just run and debug `cli.py` and all the other files locally. Run `setup.bat` or `setup.sh` to get dlls.
* I didn't like the idea of installing libraries on `pip install` because it requires packing libraries with every wheel (there is no post-install hook), that's about 20-50 megs per each version. So it downloads and installs libraries on first run (or skips that if libraries are already there). You can update current version by deleting the libraries in `%LOCALAPPDATA%/cue4parse/libs` (`~/.local/share/cue4parse/libs` on Linux).
* The PyPi distro uploads automatically on toml version change, using trusted publishing in the project settings.
* Use `from cue4parse import *` for scripting, you will have all the headers and classes used in CLI (`cue4parse` executable).
* CLI supposed to be extendable with `import cue4parse.cli as cli`, working on it.
* To use CLI just run `cue4parse` executable (must be in paths), command-line options are the same as in C# version.