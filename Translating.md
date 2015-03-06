Zikula translations are based on [gettext](https://www.gnu.org/software/gettext/). If you want to translate zikula or a module you have to look for the file zikula.pot and zikula_js.pot. Both *.pot files do have the summary of all strings to translate. You will find them in the folder ``/src/app/Resources/locale/``. These files must be translated into zikula.mo and zikula_js.mo. For this a nice tool is available. It is called [poedit](http://poedit.net/). There are other tools as well. But we use poedit normally here.

But stop! Before you now start your translation have a look if your language is already translated! You may want to look at https://github.com/zikula-communities. Even if your language is not the latest you can use it as a good starting point.

Updating your language or creating a new one is very similar. If you are starting from srcatch you open poedit and create a new po file. The po file is similar to the .pot but contains some more informations and the translation itself. While creating a new zikula.po file you will be asked the language, the translator and so on. For details see the documentation of poedit. If you have already an old translation in hand you open this one instead of creating a new one.

Attention: They must be named allways the smae than the .pot (e.g. zikula.po and zikula_js.po). The language will be identified inside the po file.

Now you can create your translation. There are in some strings special characters like %1. You should remain them in the string. There are also some special charatcters for plural. Also these should remain inside the translated string. For details of localization of gettext translations read the gettext manual.

If you save you po file automatically poedit is creating a mo file as well. This is the one, what will be used later on your site.

Inside the ``/src/app/Resources/locale/`` you have to create an folder for your langauge. It must have the standardized shoratge for your language (e.g. ``/src/app/Resources/locale/de/`` for german. In this folder you have to place the .mo files. Please be nice and place the .po files there as well. Than you will be able to update easyly later. An locale.ini is needed also. Copy the one you will find in ``/src/app/Resources/locale/en/locale.ini`` and make the apropirate changes for your language.

At the end the community would be happy to get a copy of your translation in the [Zikula community reposity](https://github.com/zikula-communities).



