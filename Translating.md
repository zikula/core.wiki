Zikula translations are based on [gettext](https://www.gnu.org/software/gettext/). If you want to translate Zikula Core or a module you have to look for the file zikula.pot and zikula_js.pot. Both *.pot files do have the summary of all translatable strings. You will find them in the folder ``/src/app/Resources/locale/``. These files must be translated into zikula.mo and zikula_js.mo. A nice tool called [poedit](http://poedit.net/) is available for this purpose. There are other tools as well, but Poedit is recommended.

Before you now start your translation have a look if your language is already translated! You may want to look at https://github.com/zikula-communities. Even if your language is not the latest you can use it as a good starting point.

Updating your language or creating a new one is very similar. If you are starting from scratch you open poedit and create a new .po file. The .po file is similar to the .pot but contains some more information and the translation itself. While creating a new zikula.po file you will be asked the language, the translator and so on. For details see the documentation of poedit. If you already have an old translation on hand you open this one instead of creating a new one.

Attention: The files must always be named the same as the .pot (e.g. zikula.po and zikula_js.po). The language will be identified inside the po file.

Now you can create your translation. In some strings there are special characters like %1. You should keep these in the string. There are also some special characters for plural strings. Also these should remain inside the translated string. For details of localization of gettext translations read the gettext manual.

If you save your .po file poedit automatically creates a .mo file as well. This is the one that will be used later on your site.

Inside the ``/src/app/Resources/locale/`` create a folder for your langauge. It must have the standardized abbreviation for your language (e.g. ``/src/app/Resources/locale/de/`` for german). In this folder you have to place the .mo files. Place the .po files there as well, then you will be able to update easily later. A locale.ini is needed also. Copy the one you will find in ``/src/app/Resources/locale/en/locale.ini`` and make the apropriate changes for your language.

At the end the community would be happy to get a copy of your translation in the [Zikula community reposity](https://github.com/zikula-communities).



