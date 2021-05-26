Given Rescuezilla supports images from a wide variety of sources, Rescuezilla generates a warning when it detects an sfdisk partition table backup file that's empty or missing.

The industry-standard Clonezilla can create this situation in certain circumstances (such as when the source image did not have a partition table), but the sfdisk file is not required for successful restore in this case. An [obsolete Redo Backup update from 2016](https://github.com/rescuezilla/rescuezilla/wiki/Bugs-in-unofficial-Redo-Backup-updates#bugs-in-louvetchs-ubuntu-1604-releases) had the issue for every backup image, which caused major issues for users of that program.

# Solution

In any case, when the partition table is not available Rescuezilla's user-interface can remap partitions to the target device.

If there is only one partition in the source image then selecting the whole disk destination (eg, /dev/sdc) might be the intended outcome.

This shouldn't apply to Clonezilla and Rescuezilla images, but if there is multiple source partitions (such as created by the Redo Backup 2016 program linked above), then before restoring to a blank disk the user would need to create partitions to hold these filesystem (eg, /dev/sdc1) before remapping the partitions. As of writing, easy-to-follow instructions for end-users has not yet been written, so please post a new help topic on the Rescuezilla Sourceforge support forum to receive instructions and continuing support until all data is restored.