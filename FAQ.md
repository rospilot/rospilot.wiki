Q: My recorded videos have hiccups in them, where a bunch of frames are dropped. How do I fix this?

A: Your disk probably got behind on writes. Try getting a faster one, or setting these properties in /etc/sysctl.conf:  
`vm.dirty_background_ratio=1`  
`vm.dirty_writeback_centisecs=100`