.. -----------------------------------------------------------------------------
    (c) Crown copyright Met Office. All rights reserved.
    The file LICENCE, distributed with this code, contains details of the terms
    under which the code may be used.
   -----------------------------------------------------------------------------

.. _lfric_release:

LFRic Release
=============

**Dependencies**
All LFRic PRs (Apps + Core), Jules Release, Other Repos Tagged

LFRic Inputs KGO Install
------------------------

* This can be done at any point once all PRs that change lfricinputs kgo
  have been committed.
* It's easiest to use the umtest nightly testing for this and will save having
  to run the suite twice.
* Alternatively, run ``cylc vip -z g=lfricinputs -S HOUSEKEEPING=false -n lfricinputs_kgo ./rose-stem``
  and wait for this to finish - all jobs should pass.
* Install the kgo by running
  ``$UMDIR/SimSys_Scripts/kgo_updates/meto_update_kgo.sh --new-release``

  * The script will ask for a clone path - this can be any lfric apps clone as
    it will not be modified.
  * The version number and PR number are not used, although an entry is
    required.
  * The kgo install directory must be updated to vnX.Y


LFRic Release
-------------

* Ensure you have a :ref:`fork <forking>` of both the ``lfric_apps`` and
  ``lfric_core`` repositories, and that the ``main`` branches in each are up to
  date with the upstream repository.
* Create an LFRic Apps Issue for the release to provide a number for the release
  script.
* In a clone of these forks, :ref:`create a branch <create_branch>` using the
  ``main`` branch as the parent.

.. important::

    Ensure you create branches from main, otherwise you will not include the
    changes from the past release.

* Move into the lfric apps clone
* Run the release script,
  ``$UMDIR/SimSys_Scripts/lfric_macros/release_lfric.py -o A.B -v X.Y -t
  TTTT -c /path/to/core -j J.K``

  * ``A.B`` - the previous version
  * ``X.Y`` - the new version
  * ``TTTT`` - the apps release issue number
  * ``/path/to/core`` - path to the lfric core clone
  * ``J.K`` - the JULES version number (this needs to have already been tagged)

* Check the output looks sensible. It should:

  * Update the version number
  * Revert any changes to ``rose-stem/site/meto/variables_*.cylc``
  * Copy the ``HEAD`` metadata to ``vnX.Y``
  * Add a blank upgrade macro to all ``versions.py`` files
  * Apply the upgrade macro - rose apps should be updated to the new version
  * Add a ``version_ab_xy.py`` upgrade file - a copy of the versions.py file
  * Reset the ``versions.py`` file with no upgrade macros

* Tag other repositories and update dependencies.yaml:

  * Ensure that the :ref:`other repositories have all been tagged<small_repo_release>`.

  * In dependencies.yaml:

    * Ensure the ``lfric_core`` ``source`` is pointing at the local clone of
      your branch.
    * Update ``ref`` for all other repositories to be the Simulation Systems tag
      ``YYYY.MM.1``, checking that the dependencies look as they should.

* If required, update the lfric modules for the Azspice and EX1A in
  ``rose-stem/site/meto/common/suite_config_*.cylc`` in both Apps and Core.
  These may already have been updated as part of a software stack upgrade, but
  if not, increase the version number here. If the modules don't exist then ask
  the spack admins to create copies of the previous versions.

* Commit your changes to both Apps and Core branches.

* Run the test suites

  * ``cylc vip -z g=all -n lfric_*X.Y ./rose-stem`` for both Apps and Core.

* Once testing is complete, update LFRic Core in ``dependencies.yaml``

  * ``source`` should be the MetOffice ssh url
  * ``ref`` should be the SimSys Tag ``YYYY.MM.X``

* Open a PR for each and with a reviewer, follow the
  :ref:`review process <github-releases>`

* Finally, the first PR post-release for both LFRic Apps and Core should now be
  made to update the version identifier back to False. This is done in:

  * LFRic Apps - ``science/shared/source/utilities/lfric_apps_version_mod.f90``
  * LFRic Core - ``lfric_core/infrastructure/source/utilities/lfric_core_version_mod.f90``

  In each of these, update the ``lfric_*_release_version`` parameter such that
  it is now ``.false.``.
  Open a new PR for each targetting ``main`` and have them committed before
  announcing the release.

  .. note::

    The ``lfric_*_release_version`` parameter will always be ``.true.`` for the
    ``stable`` branch and therefore any branches branched from here. Anyone
    looking to utilise this functionality on a version branch will need to
    update the variable for themselves.

