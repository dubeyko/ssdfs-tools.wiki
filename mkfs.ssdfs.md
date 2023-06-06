## **mkfs.ssdfs** - file system volume creation tool

### **Usage**:
`mkfs.ssdfs <options> [<device> | <image-file>]`

### **Options**:
**Service options**:
* [[-d|--debug]](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-d--debug) - show debug output.
* [[-h|--help]](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-h--help) - display help message and exit.
* [[-f|--force]](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-f--force) - force overwrite of existing filesystem.
* [[-K|--not-erase-device]](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-k--not-erase-device) - do not erase device by mkfs.
* [[-q|--quiet]](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-q--quiet) - quiet execution (useful for scripts).
* [-V|--version] - print version and exit.

**Volume global options**:
* [[-p|--pagesize size]](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-p--pagesize-size) - page size of target device.
* [[-e|--erasesize size]](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-e--erasesize-size) - erase size of target device.
* [[-s|--segsize size]](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-s--segsize-size) - segment size of target device.
* [[-D|--nand-dies count]](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-d--nand-dies-count) - NAND dies count.
* [[-i|--inode_size size]](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-i--inode_size-size) - inode size in bytes.
* [[-m|--migration-threshold]](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-m--migration-threshold) - max amount of migrating erase blocks per segment.
* [[-C|--compression (none|zlib|lzo)]](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-c--compression-nonezliblzo) - compression type support.
* [[-L|--label]](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-l--label) - set a volume label.

**Block bitmap options**:
* `[-B|--blkbmap <suboptions>]  block bitmap options.`
* Suboptions:
1. [has_copy](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-b--blkbmap-has_copy) - block bitmap has copy.
2. [compression=(none|zlib|lzo)](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-b--blkbmap-compressionnonezliblzo) - compression type.

**Offset translation table options**:
* `[-O|--offsets_table <suboptions>]  offsets table options.`
* Suboptions:
1. [has_copy](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-o--offsets_table-has_copy) - offset translation table has copy.
2. [compression=(none|zlib|lzo)](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-o--offsets_table-compressionnonezliblzo) - compression type.

**Mapping table options**:
* `[-M|--maptbl <suboptions>]  PEB mapping table options.`
* Suboptions:
1. [has_copy](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-m--maptbl-has_copy) - mapping table has copy.
2. [stripes_per_fragment=value](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-m--maptbl-stripes_per_fragmentvalue) - number of stripes per fragment.
3. [fragments_per_peb=value](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-m--maptbl-fragments_per_pebvalue) - number of fragments per erase block.
4. [log_pages=value](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-m--maptbl-log_pagesvalue) - number of logical blocks per full log.
5. [migration_threshold=value](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-m--maptbl-migration_thresholdvalue) - max amount of migrating erase blocks per segment.
6. [reserved_pebs_per_fragment=percentage](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-m--maptbl-reserved_pebs_per_fragmentpercentage) - reserved erase blocks per fragment.
2. [compression=(none|zlib|lzo)](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-m--maptbl-compressionnonezliblzo) - compression type.

**Segment bitmap options**:
* `[-S|--segbmap <suboptions>]  segment bitmap options.`
* Suboptions:
1. [has_copy](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-s--segbmap-has_copy) - segment bitmap has copy.
2. [segs_per_chain=value](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-s--segbmap-segs_per_chainvalue) - number of segments per chain.
3. [fragments_per_peb=value](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-s--segbmap-fragments_per_pebvalue) - number of fragments per erase block.
4. [log_pages=value](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-s--segbmap-log_pagesvalue) - number of logical blocks per full log.
5. [migration_threshold=value](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-s--segbmap-migration_thresholdvalue) - max amount of migration erase blocks for segment.
6. [compression=(none|zlib|lzo)](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-s--segbmap-compressionnonezliblzo) - compression type.

**B-tree options**:
* `[-T|--btree <suboptions>]  btree's options.`
* Suboptions:
1. [node_size=value](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-t--btree-node_sizevalue) - node size in bytes.
2. [min_index_area_size=value](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-t--btree-min_index_area_sizevalue) - minimal size of index area in bytes
3. [leaf_node_log_pages=value](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-t--btree-leaf_node_log_pagesvalue) - number of logical blocks per full log of leaf node.
4. [hybrid_node_log_pages=value](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-t--btree-hybrid_node_log_pagesvalue) - number of logical blocks per full log of hybrid node.
5. [index_node_log_pages=value](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-t--btree-index_node_log_pagesvalue) - number of logical blocks per full log of index node.

**User data options**:
* `[-U|--user_data_segment <suboptions>]  user data segment options.`
* Suboptions:
1. [log_pages=value](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-u--user_data_segment-log_pagesvalue) - number of logical blocks per full log.
2. [migration_threshold=value](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-u--user_data_segment-migration_thresholdvalue) - max amount of migration erase blocks for segment.
3. [compression=(none|zlib|lzo)](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-u--user_data_segment-compressionnonezliblzo) - compression type.

## **Detailed description**:
### [-d|--debug]
The --debug option enables the debug output of the application. Debug output is the precious source of information about internal logic of application. And it can be used for analyzing the wrong behavior of application and bug fixing. Please, share the debug output with developer(s) if you would like to report the issue or wrong behavior.
### **[-h|--help]**:
The --help option gives brief information of correct usage of application's options.
### **[-f|--force]**:
Potentially, formatting partition would already contains an existing file system. The --force option informs the application about intentional reformatting of the partition.
### **[-K|--not-erase-device]**:
By default mkfs.ssdfs initiates discard/erase operations for all erase blocks on partition. It is fast operation for ZNS SSD or conventional SSD with TRIM support. Otherwise, if SSD doesn't support TRIM operation, then mkfs.ssdfs simply initiates write operations that prepares a partition for correct file system operations. As a result, this operation would be significantly long for big volumes. The --not-erase-device option informs application that needs to prepare/erase only erase blocks that store created metadata. The rest space of partition will be used as it is without initial erase operation. Technically speaking, it could be OK for a brand new device. But if the partition was already formatted and be used by some file system, then, potentially, SSDFS driver can be confused and refuses to mount the newly created partition or fails to execute the file system operation. **It is recommended to use the --not-erase-device option with the caution.**
### **[-q|--quiet]**:
The --quiet option disables any output from the application. It is useful for script execution case.
### **[-p|--pagesize size]**:
The --pagesize option defines the logical block or NAND page size for creating partition. The mkfs.ssdfs supports 4K, 8K, 16K, 32K sizes (64K, 128K support under implementation). The default logical block size is 4K. However, big erase block size could require bigger default logical block size (for example, 2GB zone or erase block size requires 32K logical block size). The size can be defined in bytes or 4KB, 8KB, 16KB, 32KB keywords can be used for logical block size definition.
### **[-e|--erasesize size]**:
The --erasesize option defines the size of erase block. The mkfs.ssdfs accepts 128KB, 256KB, 512KB, 2MB, 8MB, 16MB, 32MB, 64MB, 128MB, 256MB, 512MB, 1GB, 2GB erase block size for conventional SSDs. The default erase block size is 8MB and this value is used if application doesn't receive the erase block size definition. The mkfs.ssdfs retrieves the size of zone through BLKGETZONESZ command. It doesn't need to define the erase block size for the case of ZNS SSD and SMR HDD (the defined value will be ignored by mkfs.ssdfs). The size can be defined in bytes or by means of keywords (128KB, 256KB, 512KB, 2MB, 8MB, 16MB, 32MB, 64MB, 128MB, 256MB, 512MB, 1GB, 2GB).
### **[-s|--segsize size]**:
The --segsize option defines the size of segment. Segment is a logical concept that always located on the same position of the volume. It can include one or several logical erase block(s). Segment concept implements the mechanism of write amplification decreasing by means of migration scheme. Migration scheme guarantees that logical block (or extent) lives at the same segment. Finally, it means that extent descriptor doesn't need to be updated even if content of this extent is updated. Multiple erase blocks in segment gives the opportunity of sharing one destination erase block among multiple source erase blocks during migration. Also, it provides the way to process the segment requests by multiple erase blocks in parallel. The default segment size is 8MB (one erase block) and this value is used if mkfs doesn't receive the segment size size definition. It doesn't need to define the segment size for the case of ZNS SSD and SMR HDD (the defined value will be ignored by mkfs.ssdfs). The segment can include only one zone for the case of ZNS SSD, because of limited number of open/active zones. The size can be defined in bytes or by means of keywords (128KB, 256KB, 512KB, 2MB, 8MB, 16MB, 32MB, 64MB, 128MB, 256MB, 512MB, 1GB, 2GB, 8GB, 16GB, 32GB, 64GB). 
### **[-D|--nand-dies count]**:
The --nand-dies option works only for the case of multiple erase blocks in a segment. By default, mkfs implies only one NAND die for the whole volume. It means that erase blocks for the same segment will be allocated from the same fragment of mapping table (ideally, it will be neighboring erase blocks). However, it is possible to define several NAND dies for the whole file system volume. This option assumes the presence of multiple NAND dies and several communication channels on SSD side. Generally speaking, SSDFS file system driver will split the whole volume's space on several allocation areas or groups if it was defined several NAND dies. Finally, erase blocks for the same segment will be allocated from the different allocation groups. Potentially, different erase blocks' requests can be processed in parallel by different channels and NAND dies.
### **[-i|--inode_size size]**:
The --inode_size option defines the size of raw on-disk inode. By default, SSDFS's raw inode is 256 bytes in size. However, raw inode's metadata contains 128 bytes only. The rest space can be used to keep metadata (small b-tree) or user data (small file) inline. It means that increasing the size of inode (512 bytes, 1 KB, 2 KB) can increase the capacity of area for inline metadata or user data. But increasing the size of raw inode results in growing the size of inodes b-tree.
### **[-m|--migration-threshold]**:
The --migration-threshold option defines the maximal number of erase blocks in segment migrating simultaneously. Migration scheme is the main technique of decreasing write amplification and eliminating GC overhead. It means that migration scheme implements the moving of valid blocks from exhausted erase block into clean one under pressure of metadata and user data update operations. If segment includes several erase blocks then it is possible to define the threshold of maximal number of erase blocks migrating simultaneously. Generally speaking, clean erase block(s) can be shared by multiple exhausted erase blocks during migration operation. The migration process requires some time and the duration of migration can be significant. As a result, it needs to reserve a percentage of volume space (number of erase blocks) for migration. If segment has only one erase block, then 50% of volume space needs to be reserved for migration. However, if segment includes 8 erase blocks (for example), then one erase block can be shared during migration and it needs to reserve around 12% of volume space for migration. SSDFS is using compression, compaction, and delta-encoding. Finally, these techniques can guarantee that volume space will be enough to store data and to execute data migration in the background.
### **[-C|--compression (none|zlib|lzo)]**:
The --compression option defines which compression algorithm (zlib, lzo, or none compression) should be preferably used by driver (and mkfs tool) to compress metadata and user data. The global compression algorithm can be redefined for particular metadata structure or user data.
### **[-L|--label]**:
The --label option define and set up the volume label.
### **[-B|--blkbmap has_copy]**:
By default, SSDFS file system driver saves only one copy of erase block's block bitmap in every log. The first copy of block bitmap is stored directly after segment header (that starts every log). The --blkbmap has_copy sub-option requests to store the second copy (or replica) of block bitmap with the goal to increase the reliability of the block bitmap metadata structure. The second copy of block bitmap can be stored after the log's footer. However, full log can contain multiple partial logs. Usually, the partial log has only header and has no footer. Also, **second copy of block bitmap increases the metadata payload**. Technically speaking, SSDFS file system driver could consider this option as hint and it could not store the second copy of block bitmap in every log.
### **[-B|--blkbmap compression=(none|zlib|lzo)]**:
The --compression option defines which compression algorithm (zlib, lzo, or none compression) should be used to store the block bitmap.
### **[-O|--offsets_table has_copy]**:
By default, SSDFS file system driver saves only one copy of segment's offsets table in every log. The first copy of offsets table is stored directly after segment header (that starts every log). The --offsets_table has_copy sub-option requests to store the second copy (or replica) of offsets table with the goal to increase the reliability of the offsets table metadata structure. The second copy of offsets table can be stored after the log's footer. However, full log can contain multiple partial logs. Usually, the partial log has only header and has no footer. Also, **second copy of offsets table increases the metadata payload**. Technically speaking, SSDFS file system driver could consider this option as hint and it could not store the second copy of offsets table in every log.
### **[-O|--offsets_table compression=(none|zlib|lzo)]**:
The --compression option defines which compression algorithm (zlib, lzo, or none compression) should be used to store the offsets table.
### **[-M|--maptbl has_copy]**:
By default, mkfs tool creates only one copy of mapping table. This option requests to create the backup copy of mapping table. If backup copy of mapping table has been created, then SSDFS file system driver stores the updated metadata state in main and backup copies of mapping table. The backup copy increases the reliability of mapping table and it can be used for recovering in the case of corruption discovery.
### **[-M|--maptbl stripes_per_fragment=value]**:
The whole mapping table is split on fragments and every fragment is located into dedicated erase block (or zone). Additionally, erase block's fragment can be split on stripes. The stripes_per_fragment sub-option defines the number of stripes in fragment. Potentially, requested number of stripes could be not feasible for particular volume size and/or erase block size. As a result, mkfs tool can correct requested number of stripes to a better value. The stripes concept implements multiple goals: (1) increase the reliability of operations with mapping table, (2) guarantee parallel operations with different stripes of the same fragment, (3) guarantee independent recovering operations with different stripes of the same fragment without affection of access/modification operations with particular fragment. Generally speaking, if a particular stripe of fragment is corrupted, then access/modification operations with other stripes will be available during recovery operation of the corrupted stripe of fragment.
### **[-M|--maptbl fragments_per_peb=value]**:
The whole mapping table is split on fragments and every fragment can be stored into dedicated erase block or zone. However, it is possible to store multiple fragments into one erase block (or zone). The fragments_per_peb sub-option gives the opportunity to define how many fragments should be stored into one erase block. The requested number can be corrected by mkfs tool during a volume creation.
### **[-M|--maptbl log_pages=value]**:
SSDFS is a Log-Structured File system (LFS) and it means that metadata and user data is stored in the form of logs. Every erase block (or zone) contains a sequence of logs. Log can be full or partial one. The full log has fixed size and all full logs are the same size for a particular erase block. However, a workload could require of flushing user data (or metadata) frequently without opportunity to prepare the full log. Partial log is variable in size and it is stored as a part of full log in such case. Generally speaking, full log can be represented as a sequence of partial logs. The log_pages sub-option defines the size of full log (number of logical blocks) for the case of mapping table's erase block.
### **[-M|--maptbl migration_threshold=value]**:
The --migration-threshold option defines the maximal number of erase blocks in mapping table's segment migrating simultaneously. Please, see more detailed explanation of the [--migration-threshold](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-m--migration-threshold) global option.
### **[-M|--maptbl reserved_pebs_per_fragment=percentage]**:
Usually, every erase block passes through several states during the lifetime (clean, using, used, pre-dirty, dirty). However, SSDFS treats some types of erase blocks in special way. For example, mapping table manages a superblock type of erase block (erase block is dedicated to keep the sequence of superblocks only) by means of the reserved state. It means that superblock type of erase block has been marked as reserved after allocation. Also, reserved erase block can be kept on the volume without freeing or erasing significant amount of time. The reserved_pebs_per_fragment sub-option gives the opportunity to define the percentage (or threshold) of reserved erase blocks per mapping table's fragment. This sub-option manages the distribution of reserved erase blocks among mapping table's fragment and guarantees that migration scheme can work without starvation (or absence of enough clean erase blocks in fragment).
### **[-M|--maptbl compression=(none|zlib|lzo)]**:
The --compression option defines which compression algorithm (zlib, lzo, or none compression) should be used to store the mapping table.
### **[-S|--segbmap has_copy]**:
By default, mkfs tool creates only one copy of segment bitmap. This option requests to create the backup copy of segment bitmap. If backup copy of segment bitmap has been created, then SSDFS file system driver stores the updated metadata state in main and backup copies of segment bitmap. The backup copy increases the reliability of segment bitmap and it can be used for recovering in the case of corruption discovery.
### **[-S|--segbmap segs_per_chain=value]**:
The whole segment bitmap is split on fragments. One (default value) or several fragments can be stored into one erase block (or zone). Finally, the whole segment bitmap will be distributed among several segments. The segs_per_chain sub-option provides the way to define the real number of segments to store the whole segment bitmap. However, the number of segments in chain is limited by 8 segments (because this value is limited by number of segment IDs that superblock can store). The requested number can be corrected by mkfs tool during a volume creation.
### **[-S|--segbmap fragments_per_peb=value]**:
The whole segment bitmap is split on fragments and every fragment can be stored into dedicated erase block or zone. However, it is possible to store multiple fragments into one erase block (or zone). The fragments_per_peb sub-option gives the opportunity to define how many fragments should be stored into one erase block. The requested number can be corrected by mkfs tool during a volume creation.
### **[-S|--segbmap log_pages=value]**:
SSDFS is a Log-Structured File system (LFS) and it means that metadata and user data is stored in the form of logs. Every erase block (or zone) contains a sequence of logs. Log can be full or partial one. The full log has fixed size and all full logs are the same size for a particular erase block. However, a workload could require of flushing user data (or metadata) frequently without opportunity to prepare the full log. Partial log is variable in size and it is stored as a part of full log in such case. Generally speaking, full log can be represented as a sequence of partial logs. The log_pages sub-option defines the size of full log (number of logical blocks) for the case of segment bitmap's erase block.
### **[-S|--segbmap migration_threshold=value]**:
The --migration-threshold option defines the maximal number of erase blocks in segment bitmap's segment migrating simultaneously. Please, see more detailed explanation of the [--migration-threshold](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-m--migration-threshold) global option.
### **[-S|--segbmap compression=(none|zlib|lzo)]**:
The --compression option defines which compression algorithm (zlib, lzo, or none compression) should be used to store the segment bitmap.
### **[-T|--btree node_size=value]**:
SSDFS file system uses b-trees for storing inodes, dentries, extents and multiple other metadata structures. The fundamental unit of b-tree is a node. The leaf node contains only metadata records. The hybrid and index nodes contain index records on other b-tree's nodes. But all b-tree nodes have the same size (4KB, 8KB, 16KB, 32KB, or 64KB). By default, mkfs tool creates b-tree with 8KB node size. The node_size sub-option gives the opportunity to define the node size.
### **[-T|--btree min_index_area_size=value]**:
SSDFS file system implements hybrid b-tree architecture. It means that b-tree includes three type of nodes (leaf, hybrid and index). The leaf node contains only metadata records. The hybrid node contains as leaf as index records. And index node contains only index records. The hybrid architecture of b-tree has the goal to implement more efficient the volume space usage and to reduce the write amplification. The ability to keep as leaf as index records in hybrid node(s) decreases the number of nodes for the case of small b-tree. However, it needs to define the initial size of index area in hybrid node. By default, the index area of hybrid node is equal to node's header size (for example, 265 bytes). The min_index_area_size sub-option gives the opportunity to define the minimal size of hybrid node's index area that will be used for hybrid node creation.
### **[-T|--btree leaf_node_log_pages=value]**:
SSDFS file system implements hybrid b-tree architecture. It means that b-tree includes three type of nodes (leaf, hybrid and index). The leaf node contains only metadata records. The hybrid node contains as leaf as index records. And index node contains only index records. There are three dedicated erase block types for storing of different node types in different erase blocks. Because, leaf, hybrid, and index nodes have different updates nature (or "temperature"). SSDFS is a Log-Structured File system (LFS) and it means that metadata and user data is stored in the form of logs. Every erase block (or zone) contains a sequence of logs. Log can be full or partial one. The full log has fixed size and all full logs are the same size for a particular erase block. The leaf_node_log_pages sub-option defines the size of full log (number of logical blocks) for the case of leaf nodes of b-tree.
### **[-T|--btree hybrid_node_log_pages=value]**:
SSDFS file system implements hybrid b-tree architecture. It means that b-tree includes three type of nodes (leaf, hybrid and index). The leaf node contains only metadata records. The hybrid node contains as leaf as index records. And index node contains only index records. There are three dedicated erase block types for storing of different node types in different erase blocks. Because, leaf, hybrid, and index nodes have different updates nature (or "temperature"). SSDFS is a Log-Structured File system (LFS) and it means that metadata and user data is stored in the form of logs. Every erase block (or zone) contains a sequence of logs. Log can be full or partial one. The full log has fixed size and all full logs are the same size for a particular erase block. The hybrid_node_log_pages sub-option defines the size of full log (number of logical blocks) for the case of hybrid nodes of b-tree.
### **[-T|--btree index_node_log_pages=value]**:
SSDFS file system implements hybrid b-tree architecture. It means that b-tree includes three type of nodes (leaf, hybrid and index). The leaf node contains only metadata records. The hybrid node contains as leaf as index records. And index node contains only index records. There are three dedicated erase block types for storing of different node types in different erase blocks. Because, leaf, hybrid, and index nodes have different updates nature (or "temperature"). SSDFS is a Log-Structured File system (LFS) and it means that metadata and user data is stored in the form of logs. Every erase block (or zone) contains a sequence of logs. Log can be full or partial one. The full log has fixed size and all full logs are the same size for a particular erase block. The index_node_log_pages sub-option defines the size of full log (number of logical blocks) for the case of index nodes of b-tree.
### **[-U|--user_data_segment log_pages=value]**:
SSDFS is a Log-Structured File system (LFS) and it means that metadata and user data is stored in the form of logs. Every erase block (or zone) contains a sequence of logs. Log can be full or partial one. The full log has fixed size and all full logs are the same size for a particular erase block. However, a workload could require of flushing user data (or metadata) frequently without opportunity to prepare the full log. Partial log is variable in size and it is stored as a part of full log in such case. Generally speaking, full log can be represented as a sequence of partial logs. The log_pages sub-option defines the size of full log (number of logical blocks) for the case of user data's erase block.
### **[-U|--user_data_segment migration_threshold=value]**:
The --migration-threshold option defines the maximal number of erase blocks in user data's segment migrating simultaneously. Please, see more detailed explanation of the [--migration-threshold](https://github.com/dubeyko/ssdfs-tools/wiki/mkfs.ssdfs#-m--migration-threshold) global option.
### **[-U|--user_data_segment compression=(none|zlib|lzo)]**:
The --compression option defines which compression algorithm (zlib, lzo, or none compression) should be used to store the user data.
## **Examples**:
**Create volume on conventional SSD with default configuration parameters:**
* `sudo mkfs.ssdfs /dev/sda1`

**Create volume on ZNS SSD with default configuration parameters:**
* `sudo mkfs.ssdfs /dev/nvme1n2`

**Create volume with 4KB logical block size, 8MB erase block size, 8MB segment size, and ssdfs-test label:**
* `sudo mkfs.ssdfs -p 4KB -e 8MB -s 8MB -L ssdfs-test /dev/sda2`

**Create volume with 4KB logical block size, 8MB erase block size, 32MB segment size, 4 allocation groups and ssdfs-test label:**
* `sudo mkfs.ssdfs -p 4KB -e 8MB -s 32MB -D 4 -L ssdfs-test /dev/sda2`

**Create volume with disabled compression for block bitmap, zlib compression for offset translation table, and disabling the erasing whole volume:**
* `sudo mkfs.ssdfs -B compression=none -O compression=zlib -K /dev/sda2`