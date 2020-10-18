Please consider becoming a [Patreon](https://www.patreon.com/join/rescuezilla) to help fund Rescuezilla to improve on these limitations!

* Rescuezilla only supports "imaging" (what Clonezilla calls "device-partition" mode), it does not support "cloning" (what Clonezilla calls "device-device" mode). In other words a backup operation copies your harddrive to _files_ needing to be stored on a hard drive at least temporarily before it can be restored. (now captured as its own task [#47](https://github.com/rescuezilla/rescuezilla/issues/47)) (this feature will be added in a future version)
* Restoring partitions to a different sized drive does not automatically resize the partitions (to be fixed with [#18](https://github.com/rescuezilla/rescuezilla/issues/18))
* Does not yet support backup of drives without a partition table (filesystem directly on the disk), but supports restoring a backup of this kind made with Clonezilla. This likely applies to most software/hardware RAID setups (now captured as its own task: [#43](https://github.com/rescuezilla/rescuezilla/issues/43))  (this will be improved in a future version)
* LUKS encrypted disks not officially supported by graphical wizard (should still work without issue via falling back to byte-for-byte backup/restore) (to be fixed by [#42](https://github.com/rescuezilla/rescuezilla/issues/42)) (this will be fixed in Rescuezilla v1.0.7)

See [FAQ](https://rescuezilla.com/help.html) and the [GitHub issues](https://github.com/rescuezilla/rescuezilla/issues) page for other items.

Rescuezilla is still useful for many end-users. It is actively developed and will eventually solve most of the limitations above.

Please consider becoming a [Patreon](https://www.patreon.com/join/rescuezilla) to help fund Rescuezilla's continued development!