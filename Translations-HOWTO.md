Please note: Rescuezilla is being actively developed and is generally **not** accepting any additional translations at this stage. The reason is task #67 still needs to be completed (to help stop translators wasting effort by translating lines which are not displayed to the user), and because Rescuezilla v1.0.7 will be make big changes that will mean your translation will need to be updated in a few months time. Also to a lesser extent, further translations slows the pace of Rescuezilla development due to need to test an ever larger number of configurations.

If you understand this and are willing to commit to returning to your translation to update it (once Rescuezilla v1.0.7 is closer to release), then you may follow the instructions below.

## Introduction

The main Rescuezilla program is a Perl script using the GTK+ toolkit. Localization of the Perl script is handled by the Maketext library. Localization of the GTK+ files is handled by the gettext library.

## Translations for users who are not developers

1. Download the following files:
  * [src/livecd/image/boot/grub/locale/de.ko](https://raw.githubusercontent.com/rescuezilla/rescuezilla/master/src/livecd/image/boot/grub/locale/de.ko)
  * [src/apps/graphical-shutdown/graphical-shutdown/usr/share/locale/de/LC_MESSAGES/graphical-shutdown.ko](https://raw.githubusercontent.com/rescuezilla/rescuezilla/master/src/apps/graphical-shutdown/graphical-shutdown/usr/share/locale/de/LC_MESSAGES/graphical-shutdown.ko)
  * [src/apps/rescuezilla/rescuezilla/usr/share/rescuezilla/translations-rescuezilla/de.po](https://raw.githubusercontent.com/rescuezilla/rescuezilla/master/src/apps/rescuezilla/rescuezilla/usr/share/rescuezilla/translations-rescuezilla/de.po)
  * [src/apps/rescuezilla/rescuezilla/usr/share/locale/de/LC_MESSAGES/rescuezilla.ko](https://raw.githubusercontent.com/rescuezilla/rescuezilla/master/src/apps/rescuezilla/rescuezilla/usr/share/locale/de/LC_MESSAGES/rescuezilla.ko)
2. Acknowledge that Rescuezilla is being active developed so is discouraging translations right now. If you choose to submit a translation you will be required to update it when Rescuezilla v1.0.7 is closer to release.
3. Replace the English text in the four 'MENU LABEL' and 'TEXT HELP' English sections of the isolinux.cfg file with your language
4. Modify the `msgstr` sections in the other 3 files with your translations, while trying to maintain things like linebreaks ("\n") if you can
5. Create a new GitHub issue with your translation files attached
6. Wait for a developer to integrate your translation into a build

## Translations for users are developers

Simply "Translations for users who are not developers" section. Optionally, you can do the integration work yourself to build and test your completed translation, then open a pull request.

## Generate empty translation template using xgettext

This section describes how developers can maintain consistency of Rescuezilla's translation files as active development occurs. This section is not of interest to people looking to translate Rescuezilla.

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