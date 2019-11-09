Please consider becoming a [Patreon](https://www.patreon.com/rescuezilla) to help fund Rescuezilla to improve on these limitations!

* Rescuezilla v1.0.5 officially supports backing up and restoring entire disks. Individual partition backup and restore is very immature right now and is not recommended. (to be fixed with [#4](https://github.com/rescuezilla/rescuezilla/issues/4))

* Backing up partitions to a larger drive does not automatically resize the partitions (to be fixed with [#4](https://github.com/rescuezilla/rescuezilla/issues/4))

* Backing up to a drive smaller than the original (where sufficient free space) does not automatically resize the partitions (to be fixed with [#4](https://github.com/rescuezilla/rescuezilla/issues/4))

* Software RAID not official supported by graphical wizard (hardware RAID where multiple drives transparently appear as a single device should work without issues)

* LUKS encrypted disks not officially supported by graphical wizard (should still work without issue via byte-for-byte backup/restore fallback)

See [FAQ](https://rescuezilla.com/help.html) and the [GitHub issues](https://github.com/rescuezilla/rescuezilla/issues) page for other items.

Please consider becoming a [Patreon](https://www.patreon.com/rescuezilla) to help fund Rescuezilla's continued development!