**dump.ssdfs** - erase block content dumping tool

### **Usage**:
`dump.ssdfs <options> [<device> | <image-file>]`

### **Options**:
**Service options**:
* [[-d|--debug]](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-d--debug) - show debug output.
* [[-h|--help]](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-h--help) - display help message and exit.
* [[-q|--quiet]](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-q--quiet) - quiet execution (useful for scripts).
* [-V|--version] - print version and exit.

**Volume global options**:
* [-g|--granularity] - show key volume's details.
* [-o|--output-folder] - define output folder.

**Erase block options**:
* `[-p|--peb <suboptions>] erase block dump options`

## **Detailed description**:
### [-d|--debug]
The --debug option enables the debug output of the application. Debug output is the precious source of information about internal logic of application. And it can be used for analyzing the wrong behavior of application and bug fixing. Please, share the debug output with developer(s) if you would like to report the issue or wrong behavior.
### **[-h|--help]**:
The --help option gives brief information of correct usage of application's options.
### **[-q|--quiet]**:
The --quiet option disables any output from the application. It is useful for script execution case.
