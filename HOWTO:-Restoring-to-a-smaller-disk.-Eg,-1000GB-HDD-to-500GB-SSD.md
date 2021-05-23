### Introduction

As of v2.1.3, Rescuezilla does not yet automatically shrink partitions: currently the image's final partition must always completely reside within the destination disk for the restore to succeed. This means restoring an image to a destination disk smaller than the original (when there is sufficient free space) requires a careful workaround that uses the GParted Partition Editor to shrink the final partition on the _source_ disk, before creating a new image that can be restored.

If you are not familiar with GParted Partition Editor, please make sure you have an unmodified Rescuezilla backup image and be extremely careful.

### HOWTO

* Boot Rescuezilla, close all applications and launch GParted Partition Editor
* [Shrink the final partition on the 1TB source disk so the total size doesn't exceed let's say 400GB](https://www.youtube.com/watch?t=88&v=ribKSCX85w4&feature=youtu.be)
* Make a backup of this whole disk using Rescuezilla
* Restore this pre-shrunken image your new hard drive (which will now succeed)
* Use GParted to expand the 400GB partition on your new drive to the full 500GB

### Future development

I have determined a pathway to implement the ability to [restore to partitions smaller than original (task #18)](https://github.com/rescuezilla/rescuezilla/issues/18#issuecomment-834179224), but it's a large task that won't be completed for some time. Any assistance and insight from other developers will be greatly appreciated.

Please consider becoming a [Patreon](https://www.patreon.com/join/rescuezilla) to help fund Rescuezilla's continued development!