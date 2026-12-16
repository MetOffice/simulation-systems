.. -----------------------------------------------------------------------------
    (c) Crown copyright Met Office. All rights reserved.
    The file LICENCE, distributed with this code, contains details of the terms
    under which the code may be used.
   -----------------------------------------------------------------------------

.. _gh_dev_init:

Beginning a GitHub Development
==============================

This section will guide you through the development process assuming you are
already authorised with GitHub (:ref:`gh_authorisation`) and have already
created a fork (:ref:`forking`).

.. _create_issue:

Create an Issue
---------------

An issue in GitHub can be used to document a new feature, bug, or other problem
in the codebase. There are issue templates provided to help capture all the
relevant information in each case.

They are also the main place to document the development process of a change.
Sub-issues can be created if a large piece of work wants breaking down into
smaller sections. If you are working on an issue, then assign yourself to it so
that others know that you are working on it. Issues are created in the upstream
repository.

.. admonition:: Before Opening an Issue

    **Are you using the latest version?** If not, please update to the latest
    stable release and verify the issue persists.

    **Is this a security issue?** Please do not file a public issue for
    security vulnerabilities, but get in touch with the :ref:`SSD team <simIT>`
    directly.

    **Is this a duplicate?**  Add a comment or an emoji reaction to the original
    issue rather than opening a new one.

    **Is this a support request?** Questions should be asked via the
    `simulation-systems discussion boards`_ where we'll be happy to try and help.

.. _simulation-systems discussion boards: https://github.com/MetOffice/simulation-systems/discussions

.. important::

    It is not guaranteed that opening an issue will result in action or even
    visibility by the relevant maintainers or code owners. If you think a team
    or individual should be aware of an issue, then contact them directly in
    addition to opening an issue.


.. tab-set::

    .. tab-item:: Web Browser

        Navigate to the ``Issues`` tab for the relevant **upstream** repo and
        select the ``New Issue``. Write an suitable title and description, and
        use the options on the right as desired/appropriate.

        .. image:: images/gh_screenshots/issues_light.png
            :class: only-light border

        .. image:: images/gh_screenshots/issues_dark.png
            :class: only-dark border

    .. tab-item:: gh cli

        The following command can be used to create an issue from the command
        line. The available options can be seen in the `gh cli documentation
        <https://cli.github.com/manual/gh_issue_create>`__.

        .. code-block:: shell

            gh issue create -R <OWNER>/<REPO> [options]

There is no requirement to open an issue before making a pull request, as long
as the change documentation is sufficient. For instance, small changes may not
benefit from the separate issue.

.. _clone_repo:

Clone the Repository
--------------------

A clone is a local copy of a repository - you can have a local clone of either
an upstream repository or a fork. A clone will have an active branch which
will initially be the default branch of the repository. All other branches in
the repository can be accessed using the ``switch`` command (see below). For
general development, you should now get a clone of your fork.

.. tip::

    For those familiar with svn/fcm, a clone is the git equivalent to a working
    copy. However, unlike a working copy, which can only access a single
    branch, a clone can be switched to any branch in the repository.

.. tab-set::

    .. tab-item:: gh cli

        To clone a repository using gh cli run the following command,

        .. code-block:: shell

            gh repo clone <OWNER>/<REPO> <CLONE_NAME>

        where ``CLONE_NAME`` is the desired directory name of the clone. It
        will default to the name of the repository.

        .. tip::

            Using gh cli to clone a fork will automatically add the upstream
            repository as a remote source which can be helpful.

    .. tab-item:: git commands

        To clone a repository using git, run the following in a terminal:

        .. code-block::

            git clone <URL> <CLONE_NAME>

        where ``CLONE_NAME`` is the desired directory name of the clone. It
        will default to the name of the repository.

        The ``URL`` can be found from GitHub,

        .. image:: images/gh_screenshots/clone_button_light.png
            :class: only-light border

        .. image:: images/gh_screenshots/clone_button_dark.png
            :class: only-dark border

        selecting the url as desired. Note, that this will likely be a fork
        rather than the upstream MetOffice repository shown above.

.. _create_branch:

Create a Branch
---------------

Branches for developing Simulation Systems repositories should generally be
branched from ``stable`` where this exists (some smaller repositories only
contain a ``main`` branch). Creating a branch from ``main`` may be acceptable
if the development is continuing on from a PR already committed at that
release.

To create a branch and switch to it from the command line, the syntax is,

.. tab-set::

    .. tab-item:: Web Browser

        Navigate to the GitHub repository where you would like to create a
        branch. You will need ``write`` permission for that repository in
        order to create the branch.

        Choose to view all branches in the repository,

        .. image:: images/gh_screenshots/all_branches_light.png
            :class: only-light border

        .. image:: images/gh_screenshots/all_branches_dark.png
            :class: only-dark border

        then select the new branch button,

        .. image:: images/gh_screenshots/new_branch_light.png
            :class: only-light border

        .. image:: images/gh_screenshots/new_branch_dark.png
            :class: only-dark border

        Finally, name your branch and select the source branch as desired.

    .. tab-item:: git commands

        .. code-block:: shell

            # start_point is the point to create a branch from
            # It can be eg. a branch, hash, tag
            # It will default to the current branch if not provided
            # switch will automatically change to the newly created branch
            git switch -c <branch_name> [<start_point>]

            # Or

            git branch <branch_name> <start_point>
            git switch <branch_name>

        .. tip::

            When cloning a repository only the default branch, ``main``, is
            included in your local environment. To use ``stable`` as your
            start_point for a branch then running

            ``git switch stable``

            will clone the stable branch, and it will then be available for
            future branch creation.

            Alternatively you can use ``origin/stable`` as your start_point
            which reads directly from the remote copy of your fork.

.. tip::

    If you're creating a branch to use to
    :ref:`migrate an fcm branch <branch_migration>` across to git, you'll need
    to branch from either the git_migration tag or the hash that matches your
    fcm branch origin. This can be done by filling in `<start_point>` in the
    commands above.

Targeting a Release Candidate
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

If you are developing a change which is specifically a bug fix targeting a release candidate,
then your branch must use the official release candidate branch as its `<start_point>`.

This branch will exist, if available, in the ``MetOffice`` organisation repository on Github.
The branch will be named for the release candidate, e.g. ``vn4.0_rc``.

Only changes which adhere to :ref:`Release Branch Protection Rules <releaseBranch>` shall
be accepted for changes to the release branch.

When raising a Pull Request for such a change, ensure that the `target branch` for the
Pull Request is the identical release branch.

It is important that the branch trageting the release candidate only has commits directly
addressing the bug fix on it.
Do not try to target a branch from ``main`` nor ``stable`` at the release branch and
do not include any changes merged in from ``main``.
The release branch needs a clean commit history.

Once accepted onto a release branch, then changes will be propagated in a managed way
to ``main`` and ``stable`` by release management.


Developing a Change
-------------------

Now that you have a new branch, you are ready to begin development.
See :ref:`development_index`, for advice on how to plan and implement new
developments in a Simulation Systems repository, including advice on Metadata,
KGO's and testing.

.. tip::

    To see the status of your current clone you can run ``git status``

While developing you will likely want to commit your changes and push to the
remote repository. First you will need to stage any files that have been
modified and you would like to include in your commit,

.. code-block:: shell

    git add path/to/file1 [path/to/file2...]

And then commit the change,

.. code-block:: shell

    git commit -m "An Informative Commit Message"

.. tip::

    In git you do not need to commit all modified files unlike in svn/fcm. It
    is also possible to only commit certain parts of a modified file. For more
    information see the relevant man page, ``man git add``.

Finally, you may want to push any commits stored in your local clone back to
the remote source. This allows you to share code with someone else during the
development process, or prepare to open a pull request once you're ready for a
review.

.. code-block::

    git push

.. important::

    Unlike svn/fcm, committing in git will not push your changes to the remote
    server. The ``git push`` command must also be used to do this.

