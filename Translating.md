Zikula translations are based on [gettext](https://www.gnu.org/software/gettext/). You will need to create the languge specific set of `.po` files from `*.template.po` files. A nice tool called [poedit](https://poedit.net/) is available for this purpose. There are other tools as well, but Poedit is recommended.

Before you now start your translation have a look if your language is already translated! You may want to look at https://github.com/zikula-communities. Even if your language is not the latest you can use it as a good starting point.

The templates for the translations are located in`app/Resources/translations` folder: Copy all contained files to `<filename>.<lang>.po` (for example `zikula.template.po` => `zikula.de.po`) and translate the `.po` files as usual.

Updating your language or creating a new one is very similar. If you are starting from scratch you open poedit and create a new .po file. A good idea is to use the poedit function `create the new file from po/pot`. While creating a new `zikula.<lang>.po` file you will be asked the language, the translator and so on. For details see the documentation of poedit. If you already have an old translation on hand you open this one instead of creating a new one.

Now you can create your translation. In some strings there are special characters like %1. You should keep these in the string. There are also some special characters for plural strings. Also these should remain inside the translated string. For details of localization of gettext translations read the gettext manual.

If you save your .po file poedit automatically creates a .mo file as well. But this is no longer needed. So you should switch of that function of poedit.

Some informations regarding the `route.<lang>.po` file. This one is specific. The regular translation is not working here as it is not an e.g. english - german translation but a route - german. This is very sensitive for mistakes. Take the `routes.template.po` and copy it to e.g. `routes.de.po`. Here you can make the translation by search and replace. If you do not want to have a translated route (what leads to a translated URI) you can just skip this file and stay with the english one.

At the end the community would be happy if you share a copy of your translation in the [Zikula community reposity](https://github.com/zikula-communities).