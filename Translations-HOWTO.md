Rescuezilla has already been translated into the following languages:

* English (en-US)
* French/Français (fr-FR)
* German/Deutsch (de-DE)
* Spanish/Español (es-ES)
* Portuguese (Brazilian)/Português brasileiro (pt-BR) ([Translation complete, will be released in Rescuezilla v2.1 in a few weeks](https://github.com/rescuezilla/rescuezilla/issues/128))
* Polish / Polski (pl-PL) ([Translation complete, will be released in Rescuezilla v2.1 in a few weeks](https://github.com/rescuezilla/rescuezilla/issues/135))
* Turkish/Türkçe (tr-TR) (Translation currently [in progress](https://github.com/rescuezilla/rescuezilla/issues/89))

Rescuezilla accepts all translations. If you would like to translate Rescuezilla into your own language, please follow the next section.

## How to translate Rescuezilla

1. Download the following files:
  * [src/livecd/image/boot/grub/locale/de.ko](https://raw.githubusercontent.com/rescuezilla/rescuezilla/master/src/livecd/image/boot/grub/locale/de.ko)
  * [src/apps/rescuezilla/rescuezilla/usr/share/locale/de/LC_MESSAGES/rescuezilla.ko](https://raw.githubusercontent.com/rescuezilla/rescuezilla/master/src/apps/rescuezilla/rescuezilla/usr/share/locale/de/LC_MESSAGES/rescuezilla.ko)
  * [src/apps/graphical-shutdown/graphical-shutdown/usr/share/locale/de/LC_MESSAGES/graphical-shutdown.ko](https://raw.githubusercontent.com/rescuezilla/rescuezilla/master/src/apps/graphical-shutdown/graphical-shutdown/usr/share/locale/de/LC_MESSAGES/graphical-shutdown.ko)
2. Modify the `msgstr` lines in all the files above with your translations
3. Create a new GitHub issue with your translation files attached.