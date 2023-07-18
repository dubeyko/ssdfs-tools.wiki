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
* [[-g|--granularity]](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-g--granularity) - show key volume's details.
* [[-o|--output-folder]](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-o--output-folder) - define output folder.

**Erase block options**:
* `[-p|--peb <suboptions>] erase block dump options`
* Suboptions:
1. [id=value](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-p--peb-idvalue) - define erase block ID (identification number).
2. [peb_count](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-p--peb-peb_countvalue) - define number of erase blocks for dumping.
3. [size=value](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-p--peb-sizevalue) - define the size of erase block.
4. [log_index=value](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-p--peb-log_indexvalue) - define starting log index in erase block for dumping.
5. [log_count=value](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-p--peb-log_countvalue) - define number of logs in erase block for dumping.
6. [log_size=value](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-p--peb-log_sizevalue) - define size of the full log.
7. [parse_header](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-p--peb-parse_header) - request the parsing of every log's header.
8. [parse_log_footer](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-p--peb-parse_log_footer) - request the parsing of every log's footer.
9. [parse_block_bitmap](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-p--peb-parse_block_bitmap) - request the parsing of every log's block bitmap.
10. [parse_blk2off_table](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-p--peb-parse_blk2off_table) - request the parsing of every log's offset translation table.
11. [parse_block_state_area](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-p--peb-parse_block_state_area) - request the parsing of every log's block state area.
12. [parse_all](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-p--peb-parse_all) - request the parsing of all metadata structures of every log.
13. [raw_dump](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-p--peb-raw_dump) - request dumping of raw byte stream for metadata structure.

**Raw dump options**:
* `[-r|--raw-dump <suboptions>] raw dump options`
* Suboptions:
1. [show](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-r--raw-dump-show) - store raw dump of volume's portion.
2. [offset=value](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-r--raw-dump-offsetvalue) - define the offset in bytes from volume beginning.
3. [size=value](https://github.com/dubeyko/ssdfs-tools/wiki/dump.ssdfs#-r--raw-dump-sizevalue) - define the size of raw dump in bytes.

## **Detailed description**:
### [-d|--debug]
The --debug option enables the debug output of the application. Debug output is the precious source of information about internal logic of application. And it can be used for analyzing the wrong behavior of application and bug fixing. Please, share the debug output with developer(s) if you would like to report the issue or wrong behavior.
### **[-h|--help]**:
The --help option gives brief information of correct usage of application's options.
### **[-q|--quiet]**:
The --quiet option disables any output from the application. It is useful for script execution case.
### **[-g|--granularity]**:
The --granularity option shows the key volume details: (1) logical block size, (2) erase block size, (3) segment size, (3) on-disk layout version, (4) volume size, (5) creation timestamp.
### **[-o|--output-folder]**:
The --output-folder option defines the path to store files with dump of erase blocks. Every log dump of erase block is stored into independent file.
### **[-p|--peb id=value]**:
By default, dump tool tries to store the content of all erase blocks that contains metadata and user data (and ignore clean erase blocks). However, big volume can contain a lot of erase blocks. The id sub-option provides the opportunity to select one (or several ones) particular erase block for dumping and analysis. Any SSDFS volume is a contiguous sequence of "physical" erase block of some granularity (for example, 8MB). If SSDFS volume has 8GB in size and erase block size is 8MB, then it contains 1024 erase blocks. The first erase block has 0 identification number and the last erase block has 1023 identification number.
### **[-p|--peb peb_count=value]**:
The id sub-option defines a starting erase block for dumping and peb_count sub-option defines the number of erase blocks that should be dumped by tool. If id sub-option is not defined, then tool starts from the first erase block.
### **[-p|--peb size=value]**:
If SSDFS volume is heavily corrupted, then tool can be not capable to find a valid log's header. As a result, tool cannot identify the erase block size. This granularity value is essential for dumping. It needs to provide the erase block size for such case. The size sub-option defines the size of erase block in bytes.
### **[-p|--peb log_index=value]**:
Every erase block contains a sequence of logs. Big erase block could contain thousands of logs. The log_index sub-option defines the starting log of erase block for dumping.
### **[-p|--peb log_count=value]**:
The log_count sub-option defines the number of logs in erase block for dumping. If log_index sub-option is not defined, then tool starts to dump from the first log in an erase block.
### **[-p|--peb log_size=value]**:
Potentially, a particular erase block or log could be corrupted. It means that tool could be not capable to extract the full log size value from the log's header. The log_size sub-option provides the opportunity to define the size of full erase block. However, different types of erase block can use various values of full log size.
### **[-p|--peb parse_header]**:
The parse_header sub-option requests to parse the segment header's and partial log header's metadata structure for every log during dumping. Every log starts from header that contains metadata information about log's payload (block bitmap, offset translation table, user data).
### **[-p|--peb parse_log_footer]**:
The parse_log_footer sub-option requests to parse the log footer's metadata structure of every full log. However, it needs to take into account that partial log hasn't footer.
### **[-p|--peb parse_block_bitmap]**:
The parse_block_bitmap sub-option requests to parse a block bitmap. The block bitmap contains information about state of logical blocks in an erase block (free, used, invalidated).
### **[-p|--peb parse_blk2off_table]**:
The parse_blk2off_table sub-option requests to parse an offset translation table. The offset translation table contains metadata information that provides the mechanism to convert a logical block number into the byte offset of a particular log.
### **[-p|--peb parse_block_state_area]**:
The parse_block_state_area sub option requests to parse a table of block states. This table contains a sequence of metadata structures (block state) that describe the way to extract the actual state of logical block (for example, delta-encoding logic is using this metadata structure).
### **[-p|--peb parse_all]**:
The parse_all sub-option requests to parse all metadata structures of a log (header, footer, block bitmap, offset translation table, block state table).
### **[-p|--peb raw_dump]**:
The raw_dump sub-option requests to add into the dump a raw byte stream for every parsed metadata structure.
### **[-r|--raw-dump show]**:
The show sub-option request to extract a raw byte stream of SSDFS volume's portion.
### **[-r|--raw-dump offset=value]**:
The offset sub-option defines the byte offset from volume beginning for extracting the raw dump.
### **[-r|--raw-dump size=value]**:
The size sub-option defines the size in bytes of extracting raw dump.
## **Examples**:
**Show volume details:**
* `sudo dump.ssdfs /dev/sda2`
* `sudo dump.ssdfs -g /dev/sda2`

**Parse all erase blocks and dump in current folder:**
* `sudo dump.ssdfs -o ./ -p parse_all /dev/sda2`

**Parse all erase blocks and dump in DUMP folder:**
* `sudo dump.ssdfs -o ./DUMP/ -p parse_all /dev/sda2`

**Parse all erase blocks and add raw dump of metadata structures:**
* `sudo dump.ssdfs -o ./DUMP/ -p parse_all,raw_dump /dev/sda2`

**Parse all erase blocks and dump header only:**
* `sudo dump.ssdfs -o ./DUMP/ -p parse_header /dev/sda2`

**Parse all erase blocks and dump header, block bitmap, and add raw dump:**
* `sudo dump.ssdfs -o ./DUMP/ -p parse_header,parse_block_bitmap,raw_dump /dev/sda2`

**Parse erase block with 101 identification number, dump all metadata structures, and add raw dump:**
* `sudo dump.ssdfs -o ./DUMP/ -p id=101,peb_count=1,parse_all,raw_dump /dev/sda2`

**Parse erase block with 101 identification number and dump 3 logs only:**
* `sudo dump.ssdfs -o ./DUMP/ -p id=101,peb_count=1,log_index=5,log_count=3,parse_all,raw_dump /dev/sda2`

**Show raw content:**
* `sudo dump.ssdfs -r show,offset=131072,size=4096 /dev/sda2`