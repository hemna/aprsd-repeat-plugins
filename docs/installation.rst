.. highlight:: shell

============
Installation
============


Stable release
--------------

Activate the Python environment where your APRSd server is installed.
The server supplies the ``aprsd`` package at runtime. Install the plugins
in that same environment:

.. code-block:: console

    $ python -m pip install aprsd-repeat-plugins

This is the preferred method to install, as it will always install the most recent stable release.

If you don't have `pip`_ installed, this `Python installation guide`_ can guide
you through the process.

.. _pip: https://pip.pypa.io
.. _Python installation guide: http://docs.python-guide.org/en/latest/starting/installation/


From sources
------------

The sources can be downloaded from the `Github repo`_.

You can either clone the public repository:

.. code-block:: console

    $ git clone git://github.com/hemna/aprsd-repeat-plugins

Or download the `tarball`_:

.. code-block:: console

    $ curl -OJL https://github.com/hemna/aprsd-repeat-plugins/tarball/master

From the source directory, use the same APRSd environment:

.. code-block:: console

    $ python -m pip install .


.. _Github repo: https://github.com/hemna/aprsd-repeat-plugins
.. _tarball: https://github.com/hemna/aprsd-repeat-plugins/tarball/master
