Welcome to the CUE4Parse-Python wiki!

* A fully-functional and complete replacement for [CUE4Parse.CLI](https://github.com/joric/CUE4Parse.CLI/wiki), but doesn't need building and supports Python scripting.
* It's not implementing anything, it piggybacks off the native DLLs of the project that is the most up-to-date at the moment.

Use `pip install cue4parse` to install. Run `cue4parse` for CLI. Delete `%LOCALAPPDATA%/cue4parse/libs` to update libraries.

* PyPi project page: https://pypi.org/project/cue4parse/
* Example usage: https://github.com/joric/CUE4Parse-Python/blob/main/src/cue4parse/example.py
* CLI code: https://github.com/joric/CUE4Parse-Python/blob/main/src/cue4parse/cli.py (use it as help)

## Development

You can install it locally with `pip install -e . --force` in the repository root.

If you fork it and make your own PyPi project it uploads automatically on toml version change, you just have to add trusted publishing in the project settings.

CLI supposed to be extendable with `import cue4parse.cli as cli`, working on it.

Your scripting could be very advanced, and it doesn't need disk space to read data, which is very cool.