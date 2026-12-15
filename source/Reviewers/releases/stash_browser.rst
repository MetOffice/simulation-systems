.. -----------------------------------------------------------------------------
    (c) Crown copyright Met Office. All rights reserved.
    The file LICENCE, distributed with this code, contains details of the terms
    under which the code may be used.
   -----------------------------------------------------------------------------

.. _stash_browser:

Stash Browser
=============

* Get a copy of the UM at release and from the top level run the following command, replacing XXY with the target version number:

  .. code-block::

    ./admin/stashbrowser/stashweb -i rose-meta/um-atmos/HEAD/etc/stash/STASHmaster/STASHmaster_A -o UMXXY_STASHweb

  substituting the version for ``XXY``. This will create a directory named ``UMXXY_STASHweb`` containing the stash browser files.
* Login as the UM shared account
* Copy the ``UMXXY_STASHweb`` directory created earlier to ``$UMDIR/public_html/stash/version/XX.Y``
* Edit both ``$UMDIR/public_html/stash/index.html`` adding a link to the new stash browser directory.
* Check everything looks right at https://wwwspice/~umadmin/stash
  This generates a ``UMXXY_STASHweb`` directory containing the STASH browser files. Next, complete the deployment using these steps:
* Login to the ``umadmin`` shared account
* Copy the contents of ``UMXXY_STASHweb/`` into ``$UMDIR/public_html/stash/version/XX.Y``
* Update ``$UMDIR/public_html/stash/index.html`` by adding a link to the new version directory.
* Verify the changes by visiting https://wwwspice/~umadmin/stash to confirm everything renders properly.
  Once verified, the STASH browser update is complete.

