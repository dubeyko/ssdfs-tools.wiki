**mkfs.ssdfs** - file system volume creation tool

mkfs.ssdfs: ssdfs-utils v.4.21: create volume of SSDFS file system

Usage: mkfs.ssdfs <options> [<device> | <image-file>]
Options:
	 [-B|--blkbmap has_copy,compression=(none|zlib|lzo)]	  block bitmap options.
	 [-C|--compression (none|zlib|lzo)]	  compression type support.
	 [-D|--nand-dies count]	  NAND dies count.
	 [-d|--debug]		  show debug output.
	 [-e|--erasesize size]	  erase size of target device (128KB|256KB|512KB|2MB|8MB|...).
	 [-f|--force]		  force overwrite of existing filesystem.
	 [-h|--help]		  display help message and exit.
	 [-i|--inode_size size]	  inode size in bytes (265B|512B|1KB|2KB|4KB).
	 [-K|--not-erase-device]  do not erase device by mkfs.
	 [-L|--label]		  set a volume label.
	 [-M|--maptbl has_copy,stripes_per_fragment=value,fragments_per_peb=value,log_pages=value,migration_threshold=value,reserved_pebs_per_fragment=percentage,compression=(none|zlib|lzo)]	  PEB mapping table options.
	 [-m|--migration-threshold]  max amount of migration PEBs for segment.
	 [-O|--offsets_table has_copy,compression=(none|zlib|lzo)]	  offsets table options.
	 [-p|--pagesize size]	  page size of target device (4KB|8KB|16KB|32KB).
	 [-q|--quiet]		  quiet execution (useful for scripts).
	 [-S|--segbmap has_copy,segs_per_chain=value,fragments_per_peb=value,log_pages=value,migration_threshold=value,compression=(none|zlib|lzo)]	  segment bitmap options.
	 [-s|--segsize size]	  segment size of target device (128KB|256KB|512KB|2MB|8MB|16MB|32MB|64MB|...).
	 [-T|--btree node_size=value,min_index_area_size=value,leaf_node_log_pages=value,hybrid_node_log_pages=value,index_node_log_pages=value]	  btrees' options.
	 [-U|--user_data_segment log_pages=value,migration_threshold=value,compression=(none|zlib|lzo)]	  user data segment options.
	 [-V|--version]		  print version and exit.