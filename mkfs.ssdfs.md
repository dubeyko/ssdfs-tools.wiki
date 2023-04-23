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
* `[-p|--pagesize size]        page size of target device (4KB|8KB|16KB|32KB).`
* `[-e|--erasesize size]       erase size of target device (128KB|256KB|512KB|2MB|8MB|...).`
* `[-s|--segsize size]         segment size of target device (128KB|256KB|512KB|2MB|8MB|16MB|32MB|64MB|...).`
* `[-D|--nand-dies count]      NAND dies count.`
* `[-i|--inode_size size]      inode size in bytes (265B|512B|1KB|2KB|4KB).`
* `[-m|--migration-threshold]  max amount of migration PEBs for segment.`
* `[-L|--label]                set a volume label.`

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
2. `segs_per_chain=value                   number of segments per chain`
3. `fragments_per_peb=value                number of fragments per erase block`
4. `log_pages=value                        number of logical blocks per full log`
5. `migration_threshold=value              migration threshold`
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
* `[-C|--compression (none|zlib|lzo)]	  compression type support.`
* `[-U|--user_data_segment log_pages=value,migration_threshold=value,compression=(none|zlib|lzo)]	  user data segment options.`
* Suboptions:
1. `log_pages=value                        number of logical blocks per full log.`
2. `migration_threshold=value              migration threshold`
3. `compression=(none|zlib|lzo)            compression type.`
