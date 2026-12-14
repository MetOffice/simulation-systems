.. -----------------------------------------------------------------------------
    (c) Crown copyright Met Office. All rights reserved.
    The file LICENCE, distributed with this code, contains details of the terms
    under which the code may be used.
   -----------------------------------------------------------------------------

.. _small_repo_release:

Other Repositories
==================

**Dependencies**
All PRs for each repository.


.. note::

  "Simulations Systems release tag" below refers to a tag of ``YYYY.MM.X``
  format.

1. Apply a Simulation Systems release tag to SimSys_Scripts.

2. Create a UKCA branch updating the SimSys_Scripts tag in the dependencies.yaml
   and get this reviewed and committed.

3. Follow the process of updating :ref:`Stable and Main<github-releases>` for
   these repositories:

   * ukca
   * casim
   * socrates
   * moci
   * mule (if not already done as part of a release)
   * shumlib (if not already done as part of a release)
   * gcom (if not already done as part of a release)

4. Apply a Simulation Systems release tag to each of the following. The tag
   should be added to the stable branch if one exists.

   * `ukca <https://github.com/MetOffice/ukca>`_ and create a new release with release notes
   * `casim <https://github.com/MetOffice/casim>`_ and create a new release with release notes
   * `socrates <https://github.com/MetOffice/socrates>`_ and create a new release with release notes
   * `moci <https://github.com/MetOffice/moci>`_ and create a new release with release notes
   * `gcom <https://github.com/MetOffice/gcom>`_ (if not already done as part of a release)
   * `mule <https://github.com/MetOffice/mule>`_ (if not already done as part of a release)
   * `shumlib <https://github.com/MetOffice/shumlib>`_ (if not already done as part of a release)
   * `um_aux <https://github.com/MetOffice/um_aux>`_
   * `socrates-spectral <https://github.com/MetOffice/socrates-spectral>`_
   * `rose_picker <https://github.com/MetOffice/rose_picker>`_

5. Send an email to all repository owners to let them know that the repository
   has been tagged.
