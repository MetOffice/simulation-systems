.. -----------------------------------------------------------------------------
    (c) Crown copyright Met Office. All rights reserved.
    The file LICENCE, distributed with this code, contains details of the terms
    under which the code may be used.
   -----------------------------------------------------------------------------

.. _stash_browser:

Stash Browser
=============

* Get a copy of the UM at release and from the top level run,

  .. code-block::

    ./admin/stashbrowser/stashweb -i rose-meta/um-atmos/HEAD/etc/stash/STASHmaster/STASHmaster_A -o UMXXY_STASHweb

  substituting the version for ``XXY``. This will create a directory named ``UMXXY_STASHweb`` containing the stash browser files.
* Login as the UM shared account
* Copy the ``UMXXY_STASHweb`` directory created earlier to ``$UMDIR/public_html/frozen/XX.Y/stash_browse``
* Edit both ``$UMDIR/public_html/stash.html`` and ``$UMDIR/public_html/stashtech.html`` adding a link to the new stash browser directory.
* Check everything looks right at https://wwwspice/~umadmin/stashtech.html & https://wwwspice/~umadmin/stash.html
* If everything looks correct, the stash browser has been successfully updated.

