# Operating System Abstraction Library

This library provides an abstraction layer to some commonly used Operating System functionality that differs between Linux and Windows.

## `.os.availableCommands`

This function returns the available commands for the operating system that the kdb process is running on.

Any new commands should be mirrored across Windows and Linux where possible.

## `.os.run`

Use this function to execute the OS functionality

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
```

## `.os.isProcessAlive`

This function returns a boolean if the specified PID is valid and exists on the current server.

## Available Commands

As of writing the current commands are supported:

* `mkdir`: Create a directory including an intermediate directories that do not exist
* `rmdir`: Remove an empty directory
* `pwd`: Print the current working directory
* `rm`: Delete a non read-only file, logging what is being deleted
* `rmF`: Delete any file, logging what is being deleted
* `rmFolder`: Remove a folder and all its contents
* `safeRmFolder`: Remove a folder only if it is empty
* `ln`: Create a symbolic link
* `mv`: Move a file or folder
* `cpFolder`: Copy a folder and it's contents
* `pidCheck`: If the specified PID is active on the current server
* `sigint`: Send a SIGINT signal to the specified PID
* `sigterm`: Send a SIGTERM signal to the specified PID
* `sigkill`: Send a SIGKILL signal to the specified PID
* `sleep`: Delay for a fixed amount of time (interval type is defined by the underlying OS command)
* `tail`: Return the latest lines from a file
* `procCount`: Query the number of CPU cores on the current server
* `which`: Find the full path of a shell command
* `ver`: Query the version string of the application. On Linux, this references `/etc/system-release`
* `cpuAssign`: Returns the CPU cores that the current process is assigned to