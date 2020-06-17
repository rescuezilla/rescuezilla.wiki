Please note: Rescuezilla is being actively developed and is **not** accepting any additional translations at this stage. Further translations slows the pace of Rescuezilla development due to need to test an ever larger number of configurations. Also the translations are unlikely to be kept up to date as development continues along the [roadmap](https://github.com/rescuezilla/rescuezilla/wiki/Rescuezilla-Project-Roadmap).

## Introduction

The main Rescuezilla program is a Perl script using the GTK+ toolkit. Localization of the Perl script is handled by the Maketext library. Localization of the GTK+ files is handled by the gettext library.

## Translations for users who are not developers

1. Download the following files:
  * [src/livecd/image/boot/grub/locale/de.ko](https://raw.githubusercontent.com/rescuezilla/rescuezilla/master/src/livecd/image/boot/grub/locale/de.ko)
  * [src/apps/graphical-shutdown/graphical-shutdown/usr/share/locale/de/LC_MESSAGES/graphical-shutdown.ko](https://raw.githubusercontent.com/rescuezilla/rescuezilla/master/src/apps/graphical-shutdown/graphical-shutdown/usr/share/locale/de/LC_MESSAGES/graphical-shutdown.ko)
  * [src/apps/rescuezilla/rescuezilla/usr/share/rescuezilla/translations-rescuezilla/de.po](https://raw.githubusercontent.com/rescuezilla/rescuezilla/master/src/apps/rescuezilla/rescuezilla/usr/share/rescuezilla/translations-rescuezilla/de.po)
  * [src/apps/rescuezilla/rescuezilla/usr/share/locale/de/LC_MESSAGES/rescuezilla.ko](https://raw.githubusercontent.com/rescuezilla/rescuezilla/master/src/apps/rescuezilla/rescuezilla/usr/share/locale/de/LC_MESSAGES/rescuezilla.ko)
2. Acknowledge that Rescuezilla is being active developed and is _not_ accepting any additional translations at this stage.
3. Replace the English text in the four 'MENU LABEL' and 'TEXT HELP' English sections of the isolinux.cfg file with your language
4. Modify the `msgstr` sections in the other 3 files with your translations, while trying to maintain things like linebreaks ("\n") if you can
5. Create a new GitHub issue with your translation files attached
6. Wait for a developer to integrate your translation into a build

## Translations for users who are developers

The merged branches 'german.translation.by.chcatzsf' and 'french.translation.by.louvetch' provide a possible way to structure your commits:

1. Add new locale to `src/livecd/chroot/etc/locale.nopurge`
1. Add keymap and localized boot menu in `src/livecd/image/isolinux/isolinux.cfg`
1. Add GNOME language pack (for GParted translation) in `chroot.steps.part.1.sh`
1. Generate templates for rescuezilla, drive-reset and graphical-shutdown using xgettext (see below)
1. Fill in the templates with your translations
1. Test the *.ko file syntax using `msgfmt` (see build script)
1. [Build ISO image](https://github.com/rescuezilla/rescuezilla/blob/master/docs/build_instructions/BUILD.ISO.IMAGE.md)
1. Debug any syntax errors preventing /usr/local/sbin/rescuezilla from starting
1. Once satisfied open a new pull request

## Generate empty translation template using xgettext

Generates (unpopulated) *.ko and *.po translation files using xgettext to parse the Perl scripts and GTK+ files for string literals matching certain keywords.

```
xgettext --no-location --language=Glade \
--output=./src/livecd/chroot/usr/share/locale/de/LC_MESSAGES/rescuezilla.ko \
./src/livecd/chroot/usr/share/rescuezilla/rescuezilla.glade

xgettext --join --no-location --add-comments --no-wrap --keyword \
--keyword="loc" --language=Perl \
--output=src/livecd/chroot/usr/share/rescuezilla/translations-rescuezilla/de.po \
src/livecd/chroot/usr/local/sbin/rescuezilla

```
Maketext is used by the Perl script to load text-based *.po files (from `/usr/share/rescuezilla/translations-rescuezilla/de.po`), and gettext is used by the GTK+ toolkit to load binary *.mo files from (`src/livecd/chroot/usr/share/locale/de/LC_MESSAGES/rescuezilla.mo`). These binary *.mo format files are converted from a text format by the build script using the `msgfmt` utility.