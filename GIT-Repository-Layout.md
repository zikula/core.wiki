Contributed by drak on Dec 17, 2012 - 02:56 PM at http://community.zikula.org/

In response to a common complaint I am announcing some changes to the recommended module repository structures in GIT. This doesn’t affect modules in Zikula Core 1.3 in any way but this change will make it easier to checkout modules directly into your Zikula modules/ folder.

The other reason is when a module is tagged it at Github, the archive will be autocreated without any

Most modules are currently using following the structure.

    src/
        modules/
            ModuleName/
                lib/
                    ModuleName/
                        Controller/
                            Admin.php
                            User.php
                templates/
                    modulename_user_view.tpl

The problem with this is that you cannot checkout repositories directly into Zikula’s modules/ without using cumbersome symbolic links. This vastly complicates things and is a constant source of frustration.

The following structural change should be done now for all 1.3 modules. Here is a simple example using EZComments as an example. Were’ simply going to move all the files from src/modules/EZComments up to the module’s root folder.

    git clone git@github.com:/zikula-modules/EZComments
    cd EZComments
    git mv src/modules/EZComments/* .
    git commit -a -m “Restructure repository layout”
    git push origin master

Done.

Footnote: This assumes the 1.3 module version is in the master branch. If you do have lower versions that are 1.3 compatible you should apply the changes to the lower lower branch, then switch to master and merge.
Footnote:

Another other benefit is when a module is tagged it at Github, the archive will be auto-created with the right structure.