Contributor Workflow
====================

Everyone is welcome to contribute code to the project. This document explain our contribution workflow and guidelines which help us manage the project smoothly and maintain standards.

Prerequisites
-------------

All contributors need to have an account at http://github.com and to sign the CLA agreement at http://admin.zikula.org (new registration required).


Setup
-----

This is only done once for each project you wish to contribute to.

.. note::

    In this example we'll fork the github.com/zikula/core repository.  'zikula' is the Github username, and 'core' is the repository name.  We're using 'zikula/core' to refer to this repository.  If you are contributing to another repository, say github.com/foo/bar then simply replace the username and repository accordingly, e.g 'foo/bar'.

Simply fork the project repository [github.com/zikula/core].
Clone your fork at [github.com/your_username/core].

    git clone git@github.com:your_username/core.git

Add remote named 'core' which points to the original project you forked from.

    cd core
    git remote add core git://github.com/zikula/core.git

.. note::

    'origin' points to __your__ fork repository.  'core' points to the core project (where you forked from).  Using this naming makes it easier for you to know which repository you are referring to.

Change the tracking of the master branch to the source of the fork.

    git config branch.master.remote core

.. note::
  
    By default GIT will track the master branch of your repository.  When you make updates, you want to track the main project from where you forked from.

Keeping your code up to date with rebase.

    git checkout master
    git pull –-rebase

.. note::

    We use rebase to prevent unnecessary merge commits. It rewinds your work, updates from the central repository, then replays your work on top. This keeps a linear, logical history.


Contributing
------------

This is the workflow for contributing.

Make a branch

    git branch ticket_1234
    git checkout ticket_1234

Or as a shortcut 

    git checkout -B ticket_1234

Make any changes you need and commit as often as you need.  

    git commit <file-list>

When you are ready please push your branch to __your__ github repository:

    git push

or for more clarity, specify the remote repository (your fork) and the branch name you are pushing (ticket_1234):

    git push origin ticket_1234

.. note::

In these examples we have assumed you are branching from the `master` branch, however, you must take care __where__ you branch from.  The general rule of thumb is that you commit to the lowest branch and merge all the way up to the `master` branch.  So if you were making changes for 1.3.x, that is committing changes to `release-1.3` then you should create your topic branch from `release-1.3` and then it will be easy to merge to `master`.  If you do it top down, merges will contain many unwanted file changes.


Contribution Workflow
---------------------

When you are ready to submit the branch to the main project simply visit your fork, e.g. http://github.com/bob/core, select the branch you want and then press the `PULL REQUEST` button.

The collaborator who reviews your contribution may ask you some questions or ask you to modify some stuff before completing the merge.  You can simply continue to push your branch to your fork and it will be tracked in the same PULL REQUEST at Github.


Feature Request Workflow
------------------------

If you want to contribute a feature, you must submit a feature request in the ticket tracker.  Before doing this you might want to discuss the feature on the mailing list or other medium to refine the idea.

Once the feature has been submitted to the tracker it will be assigned to a milestone by the project lead and you can begin work on the ticket as above.


Bugs Fix Workflow
-----------------

Either submit a ticket or choose a ticket you wish to contribute to.  Fix the bug in a topic branch and make a pull request.

Sometimes bug fixes are trivial enough to not require a ticket, but a detailed commit message is enough.


Commit Messages
---------------

[link to commit notice rules]     