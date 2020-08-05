# Bugs in unofficial Redo Backup updates

## Target audience

This page is intended for users of the old unofficial _Redo Backup and Recovery_ versions that were released by various authors before the Rescuezilla project unified everything. This page describes how to restore such backups using Rescuezilla, and where to get further help if required.

## Background

Before a new maintainer revived the abandoned *Redo Backup and Recovery* project in Nov 2019 under the name 'Rescuezilla', the last formally managed version of *Redo Backup and Recovery* was v1.0.4 which was released in 2012 by the original author and was based on the then-current Ubuntu 12.04 (Precise) operating system. Between 2012 and 2017, in an attempt to better support newer computer hardware and to translate Redo Backup into other languages, several intrepid users on the *Redo Backup and Recovery* Sourceforge forum uploaded their own unofficial updates based on more recent versions of the Ubuntu operating system. Historically, many end-users have created backups of important drives using these unofficial *Redo Backup and Recovery* updates -- sometimes without even realizing it, because the unofficial updates usually did not make sure their Redo version numbers were unique.

Unfortunately, some of these **old unofficial *Redo Backup and Recovery* updates contain several extremely severe bugs that can cause data to either not be backed up, or not be able to be restored correctly.** These extremely severe bugs have never been present in Rescuezilla, due to the much more diligent testing done before every release. **Users wanting to restore backups created by these old unofficial updates needs to understand how badly their existing backups may be corrupted and therefore unable to be fully restored.** This page provides bug advisories for these old unofficial updates.

To provide the best possible experience, from Rescuezilla v1.0.5.1 backups made by these old unofficial releases are restored on a best-effort basis as far as practical, including informational messages when Rescuezilla detects a corrupted backup. Some of the backups created by these unofficial updates will restore completely without any issues. Other backups created by these unofficial updates are corrupted in ways that require careful command-line intervention to salvage all data and fully restore a system. Still other backups created by these unofficial updates are impossible to restore because the data may not have been properly backed up in the first place.

If anybody has issues restoring a potentially corrupt backup using the latest Rescuezilla version, support is available on the [Rescuezilla Sourceforge support forum](https://sourceforge.net/p/rescuezilla/discussion/support/). If you need help, please create a new topic with as much detail as possible. The Rescuezilla maintainer can try and help you do what it takes to get your system bootable. It is worth re-iterating that Rescuezilla is the a formal fork of *Redo Backup and Recovery* and with diligent testing has avoided all the bugs listed below.

## Identifying Redo Backup versions

The following table describes the updates that were released between the official Redo Backup v1.0.4 and the Rescuezilla fork.

| Date         | User        | Ubuntu\* | Language    | ISO image filename            | Version       | Linux        |
| ------------ | ----------- | -------- | ----------- | ----------------------------- | ------------- | ------------ |
| 2020-06-17   | rescuezilla | 20.04    | EN/FR/DE/ES | rescuezilla-1.0.6-64bit.iso   | 1.0.6         | 5.4.0-37     |
| 2020-06-12   | redorescue† | Debian 9†| English     | redorescue-2.0.0.iso†         | 2.0.0†        | 4.9.0-12     |
| 2020-03-24   | rescuezilla | 18.04.4  | EN/FR/DE/ES | redobackup-livecd-1.0.5.1.iso | 1.0.5.1       | 5.3.0.42     |
| 2019-11-08   | rescuezilla | 18.04.3  | EN/FR/DE    | redobackup-livecd-1.0.5.iso   | 1.0.5         | 5.0.0-32     |
| 2017-06-27   | louvetch    | 16.04.2  | English     | redobackup_upgrade_en.iso     | 1.0.4         | 4.4.0-78     |
| 2017-03-27   | louvetch    | 16.04.1  | French      | redobackup_upgrade_fr.iso     | 1.0.5_fr      | 4.4.0-59     |
| 2016-02-24   | OAM775      | 12.04.5  | English     | redo_1204.5_20160223.iso      | 1.0.4         | 3.13.0-79    |
| 2016-02-23   | OAM775      | 12.04.5  | English     | redo_1204_20160222.iso        | 1.0.4         | 3.2.0-98     |
| 2015-09-18   | chcatzsf    | 14.04.3  | German      | redo_de_14.04LTS.iso          | 1.0.4 de_DE   | 3.13.0-63    |
| 2014-08-10   | BuddyNorth  | N/A      | English     | "Post awaiting moderation"    | N/A           | N/A          |
| 2014-04-04   | chcatzsf    | 13.10    | German      | redo.iso                      | 1.0.4 de_DE   | 3.11.0-12    |
| 2014-12-29   | OAM775      | 12.04.5  | English     | redo_dec_2014.iso             | 1.0.4         | 3.13.0-43    |
| 2014-08-25   | OAM775      | 12.04    | English     | redo_hwe.iso                  | 1.0.4         | 3.13.0-34    |
| 2012-11-20   | redobackup  | 12.04.1  | English     | redobackup-livecd-1.0.4.iso   | 1.0.4         | 3.2.0-23     |

\* The version numbers for the Ubuntu operating systems are form XX.YY.Z, where XX is the year 20XX, YY is the month (the month is always April or October because Ubuntu releases every 6 months) and "Z" is the 6-monthly "point release" for Ubuntu long-term support release. These "point releases" provide a more recent Linux kernel for better support for modern hardware.

† In June 2020: the original _Redo Backup and Recovery_ author [resurfaced](https://sourceforge.net/p/redobackup/discussion/general/thread/d0e37c4750/) after a 7.5 year absence to release "Redo Rescue". The Redo Rescue author has expressed little interest in adding complete and robust backwards compatibility for the unofficial _Redo Backup and Recovery_ versions (which this Wiki page is dedicated to documenting). Also Redo Rescue does not yet completely correctly support restoring the _Redo Backup and Recovery_ 1.x image format which can only be achieved [by providing optional older versions of the partclone and sfdisk utilities for proper backwards compatibility](https://github.com/rescuezilla/rescuezilla/issues/77). All this means unlike Rescuezilla that application has poor support for restoring backups created with _Redo Backup and Recovery_. The Redo Rescue author says "[We're thankful Rescuezilla exists to help users affected by circumstances such as these"](https://sourceforge.net/p/redobackup/discussion/general/thread/d0e37c4750/#d02a/c9cf/7ace/8091/64a0/b514).

---

As can be seen from the table, the authors of the unofficial Redo Backup updates did not make sure the 'Redo version' field was always kept unique. This means the only unique version number between each of the unofficial Redo Backup updates is the Linux kernel version. If you have backups created from an old CD/DVD of *Redo Backup and Recovery* and want to identify the version so you can read the bug reports on this page, you can find out by doing the following:

1. Boot the unknown *Redo Backup and Recovery* media 
2. Open a terminal (Start -> Accessories -> Terminal)
3. To get the Linux kernel version, type “uname -r” without quotes
   * Compare the output to the 'Linux' column in the table above to determine your version (you can ignore the "-generic" part)
4. To get the Ubuntu version, type “lsb_release -d” without quotes (make sure you type underscore and dash correctly).
   * Compare the output to the 'Ubuntu' column in the table above to determine your version
![](https://media.githubusercontent.com/media/rescuezilla/rescuezilla/master/docs/images/bugs.in.old.unofficial.updates/identifying.unofficial.redo.backup.updates.png)
5. Now that you have identified the version, you can check below to understand the bugs that have affected your backups
6. If you want to try and restore a backup created with an unofficial update, consider using the latest version of Rescuezilla. Rescuezilla is more stable than the old unofficial Redo Backup updates and provides important informational messages about how to recover data.
   *  If you are still having trouble getting your data to be restored and your operating system to boot (especially because of the several very high severity bugs described below), you are encouraged to ask for help on the [Rescuezilla Sourceforge support forum](https://sourceforge.net/p/rescuezilla/discussion/support/) with as much detail as possible. The Rescuezilla maintainer can walk you through the process of recovering a potentially corrupt backup and getting your system bootable.

## Bugs in louvetch's Ubuntu 16.04 releases

The most recent and most popular unofficial Redo Backup update was by Sourceforge user louvetch, who released a French-language ISO in March 2017 and an English-language ISO in June 2017, both based upon the then-current Ubuntu 16.04 (Xenial) operating system.

Please note, these bugs affect both the French language and English language ISO.

Severity | Bug | Root cause | Solution
---------- | ---------- | ---------- | ----------
Very High | Restore fails for “extended partitions” on drives formatted using traditional MBR (DOS) partition tables. Cannot restore any MBR (DOS) drive which has 5 or more partitions (which is basically every dual booted system). | The sfdisk command in Ubuntu 16.04 has removed the deprecated '-x' argument, and the script was no partition table is not being backed up using sfdisk due to deprecated '-x' argument. This Redo Backup version was not modified to handle this situation. The use of the '-x' argument leads to the sfdisk command not backing up any partition table information at all. Given the first 32,768 bytes of the disk is always backed up by Redo Backup, both MBR (DOS) partition table and primary GPT happens to get backed up and restored, but secondary partitions are not. | The data in the extended partitions was backed up, but the information about where it should be placed is lost. However it is possible to correctly restore everything but this would needs to be done manually. |
Very High | Raw data partitions (such as encrypted partitions, swap partitions, regions which are unformatted or marked as cleared) are not backed up at all | The partclone.dd command in Ubuntu 16.04 does not recognize the “-c” argument so it exits without backing up the raw partition. This unofficial update did not update the Redo Backup script to correctly handle this situation. | Given the data in the raw data partitions was not backed up, restoring this data is not possible as it was never backed up in the first place. |
High | Many high severity bugs (and even more medium/low severity bugs) affect this version because bugs in the original Redo Backup v1.0.4. | The official Redo Backup v1.0.4 script has many bugs and louvetch's Ubuntu 16.04 updates did not modify the script much. | Use Rescuezilla. It continues to be developed and has fixed many bugs affecting all other versions of Redo Backup. |

An alternative way to identify if a backup was made by this release without checking boot media is to navigate to the directory containing the backup and simply open the file ending with ‘.sfdisk’ in a text editor. If this file is empty, your backup was created by this problematic unofficial Ubuntu 16.04 update and will suffer the bugs described above.

**Estimated number of affected users: hundreds**. As of writing, these two unofficial updates have a total of about 4000 downloads, with new users continuing to download this version every day. Extended partitions are very common so potentially hundreds of users have been severely impacted by the bug across English-language and French-language users. No known discussion forum help threads have been found, but it may explain several negative reviews complaining of corruption during a restore.

Since Rescuezilla v1.0.5.1, backups created by louvetch's updates generate the following message:



![The backup's extended partition information is empty or missing. This happens with incomplete backups created by an unofficial Redo Backup update. If the backup contains extended partitions, these will not restore correctly. All data is still fully recoverable but manual intervention is required to fully restore the extended partitions. Please consult https://github.com/rescuezilla/rescuezilla/wiki/Bugs-in-unofficial-Redo-Backup-updates#bugs-in-louvetchs-ubuntu-1604-releases for information and assistance. The destination drive has not yet been modified. Do you wish to continue with the restore?](https://media.githubusercontent.com/media/rescuezilla/rescuezilla/master/docs/images/bugs.in.old.unofficial.updates/restoring.louvetch.with.rescuezilla.error.msg.en.png)
![Les informations de partition étendue de la sauvegarde sont vides ou manquantes. Cela se produit avec les sauvegardes incomplètes créées par une mise à jour non officielle de Redo Backup. Si la sauvegarde contient des partitions étendues, elles ne seront pas restaurées correctement. Toutes les donnnées peuvent encore être complètement récupérées mais une intervention manuelle est nécessaire pour restaurer complètement les partitions étendues. Veuillez consulter la page https://github.com/rescuezilla/rescuezilla/wiki/Bugs-in-unofficial-Redo-Backup-updates#bugs-in-louvetchs-ubuntu-1604-releases pour toute information et assistance. Le disque de destination n'a pas encore été modifié. Voulez-vous poursuivre la restauration ?](https://media.githubusercontent.com/media/rescuezilla/rescuezilla/master/docs/images/bugs.in.old.unofficial.updates/restoring.louvetch.with.rescuezilla.error.msg.fr.png)

**Solution:** If you are reading this because you are experiencing this issue, please know that is possible to completely recovery all data including extended partitions.
As of writing, easy-to-follow instructions for end-users has not yet been written, so please post a [new help topic on the Rescuezilla Sourceforge support forum](https://sourceforge.net/p/rescuezilla/discussion/support/) to receive instructions and continuing support until all data is restored.

## Bugs in chcatzsf's Ubuntu 13.10 and 14.04 releases (German-language only)

Sourceforge user chcatzsf created two German-language translations of *Redo Backup and Recovery*. No English-language versions of these releases were ever made.

Severity | Bug | Root cause | Solution
---------- | ---------- | ---------- | ----------
Very High | Restoring an Linux system onto a clean disk won't boot due to corrupted GRUB | The author of these two updates changed the number of bytes being being backed up from the start of the disks from the previous 32768 (which included the GRUB bootloader) to 512 bytes, which is only the MBR (DOS) partition table). | The OS and data partitions restore correctly, so it is only the GRUB boot loader which needs to be reconstructed. A Linux-based live environment such as Rescuezilla may provide a suitable environment to install the required tools to fix this issue. Please note: repairing GRUB is a relatively involved command-line process, but there are many guides available on the internet. |
High | Many high severity bugs (and even more medium/low severity bugs) affect this version because bugs in the original Redo Backup v1.0.4. | The official Redo Backup v1.0.4 script has many bugs and chcatzsf's Ubuntu 13.04/14.04 updates did not fix many of these. | Use Rescuezilla. It continues to be developed and has fixed many bugs affecting all other versions of Redo Backup. |

**Estimated number of affected users: dozens**. The versions were hosted on Dropbox which does not provide download statistics, so it's difficult to determine the popularity of this release. There does not appear to be any mirrors or other forum threads linking to these two releases, other than 3 separate Redo Backup Sourceforge threads with a combined 3500 views (it is likely that there has been far fewer than 3500 actual downloads of these two releases). Therefore, a very rough estimate is this bug likely impacted maybe a few dozen users, all using GRUB bootloaders and all German-speaking users. There are no known help threads, even on the *Redo Backup and Recovery* discussion forums.

Since Rescuezilla v1.0.5.1, backups created by chcatzsf's updates generate the following message:

![The backup's bootloader data is shorter than expected. This happens with backups created by an unofficial Redo Backup update. If the backup contained certain bootloaders like GRUB, the restored hard drive will not boot correctly without a manual fix. All data is still fully recoverable but manual intervention may required to restore the bootloader. Please consult https://github.com/rescuezilla/rescuezilla/wiki/Bugs-in-unofficial-Redo-Backup-updates#bugs-in-chcatzsfs-ubuntu-1310-and-1404-releases-german-language-only for information and assistance. The destination drive has not yet been modified. Do you wish to continue with the restore?](https://media.githubusercontent.com/media/rescuezilla/rescuezilla/master/docs/images/bugs.in.old.unofficial.updates/restoring.chcatzsf.1304.1404.with.rescuezilla.error.msg.en.png)
![Die Bootloader-Daten des Backups sind weniger als erwartet. Dies kommt bei Sicherungen vor, die durch ein inoffizielles Redo-Backup-Update erstellt wurden. Wenn das Backup bestimmte Bootloader wie GRUB enthielt, lässt sich die wiederhergestellte Festplatte ohne manuelle Fehlerbehebung nicht ordnungsgemäß starten. Alle Daten können vollständig wiederhergestellt werden, womöglich ist jedoch ein manueller Eingriff erforderlich, um den Bootloader wiederherzustellen. Informationen und Unterstützung erhalten Sie unter https://github.com/rescuezilla/rescuezilla/wiki/Bugs-in-unofficial-Redo-Backup-updates#bugs-in-chcatzsfs-ubuntu-1310-and-1404-releases-german-language-only Das Ziellaufwerk wurde noch nicht geändert. Möchten Sie mit der Wiederherstellung fortfahren?](https://media.githubusercontent.com/media/rescuezilla/rescuezilla/master/docs/images/bugs.in.old.unofficial.updates/restoring.chcatzsf.1304.1404.with.rescuezilla.error.msg.de.png)

**Solution**: If you are reading this because you are experiencing this issue, please know that it is possible to fix the broken bootloader so that all operating systems can boot again. As of writing, easy-to-follow instructions for end-users has not yet been written, so please post a [new help topic on the Rescuezille Sourceforge support forum](https://sourceforge.net/p/rescuezilla/discussion/support/) to receive instructions and continuing support until all data is restored.

## Bugs in OAM775's Ubuntu 12.04 update releases

The Sourceforge user OAM775 created five English-language update releases of *Redo Backup and Recovery* between 2014-2016.

All four OAM775's updates continued to be based on the Ubuntu 12.04 operating system base used by the official v1.0.4 release, so fewer high severity bugs were introduced compared to louvetch and chcatzsf's releases that used newer Ubuntu releases which upgraded many internal applications without updating the Redo application to handle the changed behavior. OAM775's releases still supported then-recent hardware through the newer Linux kernels available with Ubuntu "point releases": the LTS enablement stack alternatively called HWE (hardware enablement).

Other than upgrading the HWE Linux kernel, the only modification by OAM775 was to use the multi-threaded compression utility pigz as drop-in replacement to the slower single-threaded gzip.

Severity | Bug | Root cause | Solution
---------- | ---------- | ---------- | ----------
High | Many high severity bugs (and even more medium/low severity bugs) affect this version because bugs in the original Redo Backup v1.0.4. | The official Redo Backup v1.0.4 script has many bugs and OAM775's updates did not fix these. | Use Rescuezilla. It continues to be developed and has fixed many bugs affecting all other versions of Redo Backup. |

As mentioned, there aren't more bugs in OAM775's releases because they continued to use Ubuntu 12.04, so benefited from the stability of an Ubuntu long-term support release.

Popularity: OAM775's releases are hosted on Google Drive, which does not provide download statistics. There are two Sourceforge threads with a combined 10500 views (it is likely that there has been much fewer than 10500 downloads of the two releases). There is at least [one](https://virtualmedia.online.net/ubuntu/) obscure mirror, but it doesn't appear popular.

## Bugs in Rescuezilla v1.0.5 and newer

Rescuezilla is the formal continuation of the *Redo Backup and Recovery* project by a careful and diligent new maintainer. Rescuezilla is thoroughly tested using Windows, Linux, and Mac environments and does not contain any of the bugs described above. The project but has also discovered and fixed many bugs that affect all prior versions of *Redo Backup and Recovery* including the official v1.0.4 version. Even with thorough testing, bugs inevitably have been found. These are listed in the 'bug advisories' section on the Rescuezilla download page. The list is kept up to date so please regularly consult it as well as the backwards compatibility matrix.  

It is highly recommended any users of an unofficial update of Redo Backup upgrade to [the latest version of Rescuezilla](https://github.com/rescuezilla/rescuezilla/releases/latest). Rescuezilla v1.0.5.1 can restore backups made by any of the 8 unofficial updates on a best-effort basis while providing important informational messages if a corrupted backup is detected.

Rescuezilla is developing high-quality open-source software and providing world-class support to users. If you would like to see Rescuezilla continue, please consider [supporting Rescuezilla on Patreon](https://www.patreon.com/rescuezilla).
