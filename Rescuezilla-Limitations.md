Please consider becoming a [Patreon](https://www.patreon.com/join/rescuezilla) to help fund Rescuezilla to improve on these limitations!

* Rescuezilla only supports "imaging" (what Clonezilla calls "device-partition" mode), it does not support "cloning" (what Clonezilla calls "device-device" mode)
* Rescuezilla v1.0.5 officially supports backing up and restoring entire disks. Individual partition backup and restore is very immature right now and is not recommended. (to be fixed with [#4](https://github.com/rescuezilla/rescuezilla/issues/4))
* Backing up partitions to a larger drive does not automatically resize the partitions (to be fixed with [#4](https://github.com/rescuezilla/rescuezilla/issues/4))
* Backing up to a drive smaller than the original (where sufficient free space) does not automatically resize the partitions (to be fixed with [#4](https://github.com/rescuezilla/rescuezilla/issues/4))
* Does not yet support drives without a partition table (filesystem directly on the disk). This likely applies to most software/hardware RAID setups
* Software RAID not official supported by graphical wizard (hardware RAID where multiple drives transparently appear as a single device should work without issues, if the drive has a partition table)
* LUKS encrypted disks not officially supported by graphical wizard (should still work without issue via byte-for-byte backup/restore fallback)
* Only available in a 32-bit version, which probably has an impact (to be fixed with [#3](https://github.com/rescuezilla/rescuezilla/issues/3))
* Much slower backup/restore than Clonezilla (being investigated as part of [#15](https://github.com/rescuezilla/rescuezilla/issues/15))


See [FAQ](https://rescuezilla.com/help.html) and the [GitHub issues](https://github.com/rescuezilla/rescuezilla/issues) page for other items.

Rescuezilla is still useful for many end-users. It is actively developed and will eventually solve most of the limitations above.

Please consider becoming a [Patreon](https://www.patreon.com/join/rescuezilla) to help fund Rescuezilla's continued development!