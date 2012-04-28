Contributor Workflow
====================

Everyone is welcome to contribute code to the project. This document explain our contribution workflow and guidelines which help us manage the project smoothly and maintain standards.

Prerequisites
-------------

All contributors need to have an account at [Github](https://github.com) and to sign the [CLA agreement](https://github.com/zikula/core/wiki/Zikula-Contributor-License-Agreement) at https://admin.zikula.org/ (new registration required).

Setup
-----

This is only done once for each project you wish to contribute to.

.. note::

    In this example we'll fork the github.com/zikula/core repository.  'zikula' is the Github username, and 'core' is the repository name.  We're using 'zikula/core' to refer to this repository.  If you are contributing to another repository, say github.com/foo/bar then simply replace the username and repository accordingly, e.g 'foo/bar'.

Simply fork the project repository https://github.com/zikula/core by pressing the `fork` button on the website.

Now setup the local repository

    git clone -o core git://github.com/zikula/core.git

Add your fork as a remote:

    cd core
    git remote add <your_username> git@github.com:/<your_username>/core.git

.. note::

    'core' points to the main Zikula repository.  The remote called 'your_username' points to your fork.  Using this naming makes it easier for you to know which repository you are referring to.  If you are already fluent with GIT you may choose any remote naming schema you prefer.

Keeping your code up to date with rebase.

    git fetch
    git rebase master core/master
    git rebase release-1.3 core/release-1.3

.. note::

   Your public fork's only purpose is to public your patches, there is absolutely no reason to push your local `master` branch (or other branches present in the central repository you have forked from, e.g. `release-1.3`).

.. note::

    We use rebase to prevent unnecessary merge commits when syncronising with the upstream repositories. It rewinds your work, updates from the central repository, then replays your work on top. This keeps a linear, logical history.

Contributing
------------

To contribute a patch simply `git fetch` to syncronise the the remotes. Note `git fetch` does not update any checked out repositories, it just sycronises the upstream repos locally as `<remote_name>/<branch_name>`

Make a branch from the upstream remote you want to update. In the example below we'll submit a bug-fix to the `release-1.3` branch.

    git branch ticket_1234 core/release-1.3
    git checkout ticket_1234

Or as a shortcut 

    git checkout -b ticket_1234 core/release-1.3

Make any changes you need and commit as often as you need.  

    git commit <file-list>

or

    git commit -a

When you are ready please push your branch to __your__ github repository:

    git push <your_username> <branchname>

for example:

    git push drak ticket_1234

.. note::

    If the topic branch you are working on takes a long time and in the meantime others have committed changes which you might need to rely on (and only if), you can periodically rebase your local topic branch checkout like this

    git fetch
    git checkout ticket_1234
    git rebase core/release-1.3

Contribution Workflow
---------------------

When you are ready to submit the branch to the main project simply visit your fork URL, e.g. http://github.com/bob/core, select the branch you want and then press the `PULL REQUEST` button. **MAKE VERY SURE** you tell Github the correct branch you intend your patch for.

Above the PULL REQUEST dialog you will see something like

    **You're asking core to pull 3 commits into `core:master` from `drak:classloader`**

Github does not/cannot detect which branch you intend your patch for, so if this is wrong, press the `[change commits]` button then on the left where is says `Base branch · tag · commit`, you want to select the target branch for your patch.

The collaborator who reviews your contribution may ask you some questions or ask you to modify some stuff before completing the merge.  You can simply continue to push your branch to your fork and it will be tracked in the same PULL REQUEST at Github. Very occassionally you will be asked to squash or rebase your branch. If you do this, you might need to force push your topic branch to your fork with `git push your_repo +topic_1234` or `git push -f your_repo topic_1234` which are the same.

When your branch has been merged, you can remove it from your public fork with `git push your_repo :topic_1234` and of course you can delete it locally with `git branch -d topic_1234` (note you need to checkout another branch before GIT will allow you to delete the branch).

Feature Request Workflow
------------------------

If you want to contribute a feature, you must submit a feature request in the ticket tracker.  Before doing this you might want to discuss the feature on the mailing list or other medium to refine the idea.

Once the feature has been submitted to the tracker it will be assigned to a milestone by the project lead and you can begin work on the ticket as above.

Bugs Fix Workflow
-----------------

Either submit a ticket or choose a ticket you wish to contribute to.  Fix the bug in a topic branch and make a pull request.

Sometimes bug fixes are trivial enough to not require a ticket, but a detailed commit message is enough.

Guidelines
-----------

Please follow these guidelines when contributing

  * [Coding Standards](https://github.com/zikula/core/wiki/Coding-Standards)
  * [Commit Guidelines](https://github.com/zikula/core/wiki/Commit-Guidelines)
