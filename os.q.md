# Operating System Abstraction Library

This library provides an abstraction layer to some commonly used Operating System functionality that differs between Linux and Windows.

## `.os.availableCommands`

This function returns the available commands for the operating system that the kdb process is running on.

Any new commands should be mirrored across Windows and Linux where possible.

## `.os.run`

Use this function to execute the OS functionality. As of writing the current commands are supported:

* `mkdir`: Create a directory including an intermediate directories that do not exist
* `rmdir`: Remove an empty directory
* `pwd`: Print the current working directory
* `rm`: Delete a non read-only file, logging what is being deleted
* `rmF`: Delete any file, logging what is being deleted

### Example

```q
q) .os.run[`pwd;::]
Running system command: "echo %cd%"
"C:\\Users\\jasra_000\\git\\kdb-common "

/ Ensure the file library is loaded
q) newFolder:.convert.hsymToString ` sv .file.getCwd[],`mkdirTest
q) .os.run[`mkdir; newFolder]
Running system command: "mkdir C:\Users\jasra_000\git\kdb-common\mkdirTest"
q)