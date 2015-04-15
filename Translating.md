Zikula translations are based on [gettext](https://www.gnu.org/software/gettext/). You will need to create `.po` and `.mo` files from `.pot` files. A nice tool called [poedit](http://poedit.net/) is available for this purpose. There are other tools as well, but Poedit is recommended.


Before you now start your translation have a look if your language is already translated! You may want to look at https://github.com/zikula-communities. Even if your language is not the latest you can use it as a good starting point.

There currently are two different places where translations are stored.

1. The legacy `app/Resources/locale` folder: Have a look for the files zikula.pot and zikula_js.pot. Both *.pot files do have the summary of all translatable strings. These files must be translated into zikula.mo and zikula_js.mo and then placed into `app/Resources/locale/{lang}/LC_MESSAGES` (where `{lang}` is the standardized abbreviation for your language (e.g. `de` for german). A locale.ini is needed also. Copy the one you will find in ``/src/app/Resources/locale/en/locale.ini`` and make the appropriate changes for your language. To translate a module in Zikula 1.4.x, the file name must be in the format `modulename.mo`. To translate a module in Zikula 1.3.x, the file name must be in the format `module_modulename.mo`.

2. The new `app/Resources/translations` folder: Copy all contained files to `<filename>.<lang>.po` (for example `routes.template.po` => `routes.de.po`) and translate the `.po` files as usual.

Updating your language or creating a new one is very similar. If you are starting from scratch you open poedit and create a new .po file. The .po file is similar to the .pot but contains some more information and the translation itself. While creating a new zikula.po file you will be asked the language, the translator and so on. For details see the documentation of poedit. If you already have an old translation on hand you open this one instead of creating a new one.

Attention: The files must always be named the same as the .pot (e.g. zikula.po and zikula_js.po). The language will be identified inside the po file.

Now you can create your translation. In some strings there are special characters like %1. You should keep these in the string. There are also some special characters for plural strings. Also these should remain inside the translated string. For details of localization of gettext translations read the gettext manual.

If you save your .po file poedit automatically creates a .mo file as well. This is the one that will be used later on your site.

At the end the community would be happy to get a copy of your translation in the [Zikula community reposity](https://github.com/zikula-communities).