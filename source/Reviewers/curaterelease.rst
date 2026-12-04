.. -----------------------------------------------------------------------------
    (c) Crown copyright Met Office. All rights reserved.
    The file LICENCE, distributed with this code, contains details of the terms
    under which the code may be used.
   -----------------------------------------------------------------------------

Curating a Release
==================

.. toctree::
    :maxdepth: 1

    releases/software_stack
    releases/release_notes
    releases/partner_testing
    releases/shumlib_release
    releases/mule_release
    releases/other_repos
    releases/jules_release
    releases/um_main_release
    releases/lfric_release
    releases/standard_suites
    releases/stash_browser
    releases/umdp_release
    releases/milestones
    releases/shared_accounts

.. _reference-tagging:

Code Review Deadline
--------------------

In the weeks leading up to the deadline, announcements should be made on the
`Simulation Systems Discussion Board <https://github.com/MetOffice/simulation-systems/discussions>`_
to remind the community of the upcoming deadline.

Shortly after the deadline Issues that are not in review should be removed
from the milestone. This is done here to give the assignees time to assess their
work before the release happens.

.. code-block::

    python SimSys_Scripts/gh_review_project/cr_deadline.py --milestone=<title>

    with an optional argument ``--dry`` to dry run the changes before doing them
    for real.

Release Issue
-------------

Open a Release Curation Issue in the ``git_playground``, using the release
Issue template.

.. _github-releases:

Stable + Main Release
---------------------

This section describes the process of merging main and stable. It assumes that
any required release changes have already been merged into main and that all
sources in the dependencies.yaml file are as they should be. This section is
relevant for all repositories with a stable and main branch setup.

The release process will be completed by 2 people with commit privilege to the
relevant repository. One will have developed the release branch and the other
will review it (**developer** and **reviewer** below). It's also worth making
sure both people have signed the relevant CONTRIBUTORS file - do this in a
separate PR first if not.

* Before starting, an ``admin`` on the repository will need to update some
  rulesets:

  * ``prevent_updates``

    * Set ``stable`` as an excluded branch

  * ``main``

    * Disable the ``Require Linear History`` setting
    * Set the only allowed merge method as ``merge`` (remove ``squash``)

* The **developer** should open a PR directly in the MetOffice repository by
  going to the Pull Requests tab and selecting the New Pull Request button.
  Target the ``stable`` branch. Github will request a review from all relevant
  code owners (which may be many for large releases). There is no need to wait
  for approvals, but leave a comment advising owners there is no requirement to
  complete a review.

  .. image:: images/gh_screenshots/main_stable_light.png
    :class: only-light border

  .. image:: images/gh_screenshots/main_stable_dark.png
    :class: only-dark border

* The **reviewer** will then review and commit the PR. When committing the
  branch, ensure that the merge method is ``merge``. This should be the default
  for the ``stable`` branch as we want to keep the history of ``main`` in the
  ``stable`` branch.

  If there have been any changes to the CONTRIBUTORS file during the release,
  the CLA Check action will fail in this PR. It is not a required status check
  when merging to ``stable`` so it can be safely ignored.
* The **developer** will then create another new PR as above, to merge the
  ``stable`` branch into ``main``.

  .. image:: images/gh_screenshots/stable_main_light.png
    :class: only-light border

  .. image:: images/gh_screenshots/stable_main_dark.png
    :class: only-dark border

* The **reviewer** can now ``merge`` the second PR.
* The admin **must** now revert the 2 settings above in ``main`` and remove the
  exception for ``stable`` in the ``prevent updates`` ruleset from earlier.
* :ref:`Tag <tagging>` the release.

Release Branch
^^^^^^^^^^^^^^

In some circumstances Simulation Systems may decide to manage a release via a
release branch.

This can help with:

* extended testing windows for suite owners and partners;
* managing major releases with known backwards incompatibilities.
* ``stable`` and ``main`` are available to developers whilst the release branch
  is progressed to the actual release.

If it is decided to manage a release branch release, then this shall be
communicated, prior to the release, on the ``Release Curation`` issue and via the
discussion forum, linking to the issue.

A release branch release follows all of the process described for the
``Stable + Main Release``,
up until the :ref:`Tag <tagging>` final step.

* The :ref:`Tag <tagging>` step is done, but the Tag provided is is a designated
  ``Release Candidate`` tag.  This shall follow the tagging rules, and
  then append ``-rc1`` to the release candidate tag string.

  * A Github ``pre-release`` is created using this tag.

* Immediately a branch is cut, for each code base that is part of the release
  candidate, on the ``MetOffice`` organisation repository.

  * The branch shall be named by the intended release tag with ``-rc`` appended.
  * This branch is now a permanent part of the repository on Github.
  * Branch protection rules to ensure it is not deleted are added.

* The release candidate tag is distributed for enhanced testing.
* Pull Requests may be raised to the release branch.

  * These shall adhere to :ref:`Release Branch Protection Rules <releaseBranch>`

* More than one release candidate tag may be added to the release branch during
  testing.

* Once a release candidate has completed adoption evaluation then any remaining
  changes shall be sent to ``stable`` via a Pull Request.

  * This then represents a :ref:`Hot Fix Release <hotfix>`
  * As such, these changes will also be included in the ``main`` branch
    using the :ref:`hotfix` process.

* The release is finalised using the ``stable`` branch:

  * Internal version identifiers updates
  * Release Tagged :ref:`Tag <tagging>` the release.
  * The ``release`` branch is then no longer required and
    may be subsequently deleted.

* If a release candidate completely fails adoption testing then:

  * specific commits shall be removed from the ``stable`` && ``main`` branches.

Release Patch Releases
""""""""""""""""""""""

Once a release is published and the ``release`` branch removed, then
no further patch releases relatvie to that release may be created.

.. _releaseBranch:

Release Branch Protection Rules
"""""""""""""""""""""""""""""""

* Only specific change sets shall be accepted onto a release branch

  * Code changes that improve the release's ability to be adopted by
    suite owners and partners
  * Bug fixes that directly affect the release candidate.

* No new features shall be added to the release branch.
* No macros may be added to the release branch.

.. _hotfix:

Hotfix Release
--------------

This section describes the process of applying a hotfix to the most recent
release. This section is relevant for all repositories with a stable and main
branch setup. The hotfix process will be completed by 2 people with commit
privilege to the relevant repository. One will have developed the hotfix branch
and the other will review it (**developer** and **reviewer** below).

* Before starting, an ``admin`` on the repository will need to update some
  rulesets:

  * ``prevent_updates``

    * Set ``stable`` as an excluded branch

  * ``stable``

    * Set the only allowed merge method as ``squash`` (remove ``main``)

  * ``main``

    * Disable the ``Require Linear History`` setting
    * Set the only allowed merge method as ``merge`` (remove ``squash``)
    * Disable the ``Require branches to be up to date before merging`` setting
      (if commits have been pushed to ``main`` since the release, this would
      require ``stable`` to be updated with those, which isn't desired).

* The **developer** will make the hotfix change, making sure the branch has been
  created from ``stable``. Open a PR for this change targetting ``stable`` and
  get it reviewed and committed. The **reviewer** should ``squash`` this change
  into ``stable``.
* The **developer** will then create another new PR, to merge the
  ``stable`` branch into ``main``.

  .. image:: images/gh_screenshots/stable_main_light.png
    :class: only-light border

  .. image:: images/gh_screenshots/stable_main_dark.png
    :class: only-dark border

* The **reviewer** can now ``merge`` the second PR.
* The admin **must** now revert the ruleset changes made above.
* :ref:`Tag <tagging>` the hotfix.

.. _tagging:

Tags and Releases
^^^^^^^^^^^^^^^^^

* All repositories will be tagged with the Simulation Systems release tag in the
  format YYYY.MM.X.

* In an upto-date clone of the repository, switch to the commit that you would
  like to create a tag from (probably ``git switch stable``):

  .. code-block:: shell

    git tag <tag_name>
    git push origin <tag_name>

* If appropriate, a release can be created and tagged,

  * From the GitHub repo, select ``releases`` and then ``Draft a new release``.
  * Create a new tag and title the release with the same name, eg. ``vn14.0``.
  * Follow the instructions for :ref:`release_notes`.
  * Then ``Publish release``.

