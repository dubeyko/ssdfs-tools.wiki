**recoverfs.ssdfs** - tool of extracting data from unrecoverable volume

### **Usage**:
`recoverfs.ssdfs <options> <device> <root-folder>`

### **Options**:
**Service options**:
* [[-d|--debug]](https://github.com/dubeyko/ssdfs-tools/wiki/recoverfs.ssdfs#-d--debug) - show debug output.
* [[-h|--help]](https://github.com/dubeyko/ssdfs-tools/wiki/recoverfs.ssdfs#-h--help) - display help message and exit.
* [[-q|--quiet]](https://github.com/dubeyko/ssdfs-tools/wiki/recoverfs.ssdfs#-q--quiet) - quiet execution (useful for scripts).
* [-V|--version] - print version and exit.

**Main options**:
* [[-j|--threads]] - define number of threads.

**Timestamp options**:
* `[-t|--timestamp <suboptions>] define timestamp of files state`
* Suboptions:
1. [year=value] - define year of timestamp.
2. [month=value] - define month of timestamp.
3. [day=value] - define day of timestamp.
4. [hour=value] - define hour of timestamp.
5. [minute=value] - define minute of timestamp.

## **Detailed description**:
### [-d|--debug]
The --debug option enables the debug output of the application. Debug output is the precious source of information about internal logic of application. And it can be used for analyzing the wrong behavior of application and bug fixing. Please, share the debug output with developer(s) if you would like to report the issue or wrong behavior.
### **[-h|--help]**:
The --help option gives brief information of correct usage of application's options.
### **[-q|--quiet]**:
The --quiet option disables any output from the application. It is useful for script execution case.
