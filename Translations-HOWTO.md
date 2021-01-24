Rescuezilla has already been translated into the following languages:

* English (en-US)
* French/Français (fr-FR)
* German/Deutsch (de-DE)
* Spanish/Español (es-ES)
* Portuguese (Brazilian)/Português brasileiro (pt-BR)
* Polish / Polski (pl-PL)
* Italian / Italiano (it-IT)
* Greek / Ελληνικά (el-GR) ([translation complete](https://github.com/rescuezilla/rescuezilla/issues/171#issuecomment-765167739))
* Japanese / 日本語 (ja-JP) ([Translation complete (needs review)](https://github.com/rescuezilla/rescuezilla/issues/176))
* Turkish/Türkçe (tr-TR) ([awaiting translation](https://github.com/rescuezilla/rescuezilla/issues/89))
* 简体中文/Chinese (Simplified) (zh-CN) ([translation in progress by user XuCpeng](https://github.com/XuCpeng/rescuezilla/commit/da77611eaaedddc01807058c6de9d3cd3c0ab131))

Rescuezilla accepts all translations. If you would like to translate Rescuezilla into your own language, please follow the next section.

## How to translate Rescuezilla

1. Download the following files:
    * [src/livecd/image/boot/grub/locale/de.ko](https://raw.githubusercontent.com/rescuezilla/rescuezilla/master/src/livecd/image/boot/grub/locale/de.ko)
    * [src/apps/rescuezilla/rescuezilla/usr/share/locale/de/LC_MESSAGES/rescuezilla.ko](https://raw.githubusercontent.com/rescuezilla/rescuezilla/master/src/apps/rescuezilla/rescuezilla/usr/share/locale/de/LC_MESSAGES/rescuezilla.ko)
    * [src/apps/graphical-shutdown/graphical-shutdown/usr/share/locale/de/LC_MESSAGES/graphical-shutdown.ko](https://raw.githubusercontent.com/rescuezilla/rescuezilla/master/src/apps/graphical-shutdown/graphical-shutdown/usr/share/locale/de/LC_MESSAGES/graphical-shutdown.ko)
2. Modify the `msgstr` lines in all the files above with your translations
    * No need to translate words within _curly_ brackets, such as `Partition {partition_number}` because Rescuezilla replaces the `{partition_number}` part  with the correct value. Please translate the rest of the line though.
    * Words surrounded by _normal brackets_ like `Show hidden devices (for advanced users)` should be completely translated as normal.
3. Create a new GitHub issue with your translation files attached.