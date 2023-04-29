## **mkfs.ssdfs** - file system volume creation tool

### **Usage**:
`mkfs.ssdfs <options> [<device> | <image-file>]`

### **Options**:
**Service options**:
* `[-d|--debug]                show debug output.`
* `[-h|--help]                 display help message and exit.`
* `[-f|--force]                force overwrite of existing filesystem.`
* `[-K|--not-erase-device]     do not erase device by mkfs.`
* `[-q|--quiet]                quiet execution (useful for scripts).`
* `[-V|--version]              print version and exit.`

**Volume global options**:
* `[-p|--pagesize size]                page size of target device.`
* `[-e|--erasesize size]               erase size of target device.`
* `[-s|--segsize size]                 segment size of target device.`
* `[-D|--nand-dies count]              NAND dies count.`
* `[-i|--inode_size size]              inode size in bytes.`
* `[-m|--migration-threshold]          max amount of migration erase blocks for segment.`
* `[-C|--compression (none|zlib|lzo)]  compression type support.`
* `[-L|--label]                        set a volume label.`

**Block bitmap options**:
* `[-B|--blkbmap <suboptions>]  block bitmap options.`
* Suboptions:
1. `has_copy                     block bitmap has copy.`
2. `compression=(none|zlib|lzo)  compression type.`

**Offset translation table options**:
* `[-O|--offsets_table <suboptions>]  offsets table options.`
* Suboptions:
1. `has_copy                     offset translation table has copy.`
2. `compression=(none|zlib|lzo)  compression type.`

**Mapping table options**:
* `[-M|--maptbl <suboptions>]  PEB mapping table options.`
* Suboptions:
1. `has_copy                               mapping table has copy.`
2. `stripes_per_fragment=value             number of stripes per fragment`
3. `fragments_per_peb=value                number of fragments per erase block`
4. `log_pages=value                        number of logical blocks per full log`
5. `migration_threshold=value              migration threshold`
6. `reserved_pebs_per_fragment=percentage  reserved erase blocks per fragment`
2. `compression=(none|zlib|lzo)            compression type.`

**Segment bitmap options**:
* `[-S|--segbmap <suboptions>]  segment bitmap options.`
* Suboptions:
1. `has_copy                               segment bitmap has copy.`
2. `segs_per_chain=value                   number of segments per chain.`
3. `fragments_per_peb=value                number of fragments per erase block.`
4. `log_pages=value                        number of logical blocks per full log.`
5. `migration_threshold=value              max amount of migration erase blocks for segment.`
6. `compression=(none|zlib|lzo)            compression type.`

**B-tree options**:
* `[-T|--btree <suboptions>]  btree's options.`
* Suboptions:
1. `node_size=value                        node size in bytes.`
2. `min_index_area_size=value              minimal size of index area in bytes`
3. `leaf_node_log_pages=value              number of logical blocks per full log of leaf node.`
4. `hybrid_node_log_pages=value            number of logical blocks per full log of hybrid node.`
5. `index_node_log_pages=value             number of logical blocks per full log of index node.`

**User data options**:
* `[-U|--user_data_segment <suboptions>]  user data segment options.`
* Suboptions:
1. `log_pages=value                        number of logical blocks per full log.`
2. `migration_threshold=value              max amount of migration erase blocks for segment.`
3. `compression=(none|zlib|lzo)            compression type.`

## **Detailed description**:
### [-d|--debug]
The --debug option enables the debug output of the application. Debug output is the precious source of information about internal logic of application. And it can be used for analyzing the wrong behavior of application and bug fixing. Please, share the debug output with developer(s) if you would like to report the issue or wrong behavior.
### **[-h|--help]**:
The --help option gives brief information of correct usage of application's options.
### **[-f|--force]**:
Potentially, formatting partition would already contains an existing file system. The --force option informs the application about intentional reformatting of the partition.
### **[-K|--not-erase-device]**:
