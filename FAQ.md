Q: My recorded videos have hiccups in them, where a bunch of frames are dropped. How do I fix this?

A: Your disk probably got behind on writes. Try getting a faster one, or setting these properties in /etc/sysctl.conf:  
`vm.dirty_background_ratio=1`  
`vm.dirty_writeback_centisecs=100`

Q: My wifi card lists `(no IR)` for the AP channels that I want to use. How do I fix this?

A: Check that the correct regulatory domain is set in `/etc/default/crda`. You can also check the current applied domain with `iw reg get`