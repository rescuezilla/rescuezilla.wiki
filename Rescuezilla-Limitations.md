Please consider becoming a [Patreon](https://www.patreon.com/join/rescuezilla) to help fund Rescuezilla to improve on these limitations!

* Rescuezilla v1.0.6 only officially supports backing up and restoring **_entire_ disks**. "Surgical" backup and restore of individual partitions is _very_ immature and is not recommended. (now captured as its own task [#46](https://github.com/rescuezilla/rescuezilla/issues/46)) (this will be fixed in Rescuezilla v1.0.7)
* Rescuezilla only supports "imaging" (what Clonezilla calls "device-partition" mode), it does not support "cloning" (what Clonezilla calls "device-device" mode). In other words a backup operation copies your harddrive to _files_ needing to be stored on a hard drive at least temporarily before it can be restored. (now captured as its own task [#47](https://github.com/rescuezilla/rescuezilla/issues/47)) (this will be fixed in Rescuezilla v1.0.7)
* Backing up partitions to a larger drive does not automatically resize the partitions (to be fixed with [#18](https://github.com/rescuezilla/rescuezilla/issues/18))
* Rescuezilla does not support restoring to drives smaller than the original (even when unallocated space is sufficient). Rescuezilla only supports backing up whole disks and restoring to drives of equal size or larger. (This will be fixed for Rescuezilla v1.0.7)
* Does not yet support drives without a partition table (filesystem directly on the disk). This likely applies to most software/hardware RAID setups (now captured as its own task: [#43](https://github.com/rescuezilla/rescuezilla/issues/43))  (this will be fixed in Rescuezilla v1.0.7)
* Only supports /dev/sdX and /dev/nvmeXnY device nodes. Does not yet support device nodes like /dev/mmcblkX etc, due to pre-existing architectural decisions (now captured as its own task [#95](https://github.com/rescuezilla/rescuezilla/issues/95)) (this will be fixed in Rescuezilla v1.0.7)
* Software RAID not supported by graphical wizard (to be fixed by [#45](https://github.com/rescuezilla/rescuezilla/issues/45))
* Hardware RAID where multiple drives transparently appear as a single device should work without issues ONLY if [the drive has a partition table (#43)](https://github.com/rescuezilla/rescuezilla/issues/43) (this will be investigated for Rescuezilla v1.0.7)
* LUKS encrypted disks not officially supported by graphical wizard (should still work without issue via falling back to byte-for-byte backup/restore) (to be fixed by [#42](https://github.com/rescuezilla/rescuezilla/issues/42)) (this will be fixed in Rescuezilla v1.0.7)
* Disks configured with Linux Logical Volume Manager (LVM) have limited byte-for-byte backup/restore and then only for certain configurations. (to be fixed by [#44](https://github.com/rescuezilla/rescuezilla/issues/44))  (this will be fixed in Rescuezilla v1.0.7)

See [FAQ](https://rescuezilla.com/help.html) and the [GitHub issues](https://github.com/rescuezilla/rescuezilla/issues) page for other items.

Rescuezilla is still useful for many end-users. It is actively developed and will eventually solve most of the limitations above.

Please consider becoming a [Patreon](https://www.patreon.com/join/rescuezilla) to help fund Rescuezilla's continued development!