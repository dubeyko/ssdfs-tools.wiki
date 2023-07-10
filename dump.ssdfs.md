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
* Suboptions:
1. id=value - define erase block ID (identification number).
2. peb_count=value - define number of erase blocks for dumping.
3. size=value - define the size of erase block.
4. log_index=value - define starting log index in erase block for dumping.
5. log_count=value - define number of logs in erase block for dumping.
6. log_size=value - define size of the full log.
7. parse_header
8. parse_log_footer
9. parse_block_bitmap
10. parse_blk2off_table
11. parse_block_state_area
12. parse_all
13. raw_dump

**Raw dump options**:
* `[-r|--raw-dump <suboptions>] raw dump options`
* Suboptions:
1. show
2. offset=value
3. size=value

## **Detailed description**:
### [-d|--debug]
The --debug option enables the debug output of the application. Debug output is the precious source of information about internal logic of application. And it can be used for analyzing the wrong behavior of application and bug fixing. Please, share the debug output with developer(s) if you would like to report the issue or wrong behavior.
### **[-h|--help]**:
The --help option gives brief information of correct usage of application's options.
### **[-q|--quiet]**:
The --quiet option disables any output from the application. It is useful for script execution case.
