=============
version-query
=============

Zero-overhead package versioning for Python.

.. image:: https://img.shields.io/pypi/v/version-query.svg
    :target: https://pypi.org/project/version-query
    :alt: package version from PyPI

.. image:: https://github.com/mbdevpl/version-query/actions/workflows/test.yml/badge.svg?branch=main
    :target: https://github.com/mbdevpl/version-query/actions
    :alt: build status from GitHub

.. image:: https://codecov.io/gh/mbdevpl/version-query/branch/main/graph/badge.svg
    :target: https://codecov.io/gh/mbdevpl/version-query
    :alt: test coverage from Codecov

.. image:: https://api.codacy.com/project/badge/Grade/437ab82bd6324530847fe8ed833f8d78
    :target: https://app.codacy.com/gh/mbdevpl/version-query
    :alt: grade from Codacy

.. image:: https://img.shields.io/github/license/mbdevpl/version-query.svg
    :target: NOTICE
    :alt: license

Package versioning toolkit for Python which relies on git tags, git history traversal
and status of git repository to generate a very fine-grained version number.

Aren't you tired hardcoding the version numbers when maintaining a Python package?!

And wouldn't you like have fine-grained versioning scheme with version changing with each commit,
for easier development, testing and pre-release deployment?!

Search no more!

As long as you use git and you mark your releases using git tags, version-query will do the rest.

It's 21st century, stop hardcoding version numbers!

.. contents::
    :backlinks: none


Overview
========

There are two main ways of using version-query - at runtime or at build time.

Using at runtime
----------------

When using this way, version-query is needed as a runtime dependency of your package.

If, for example, you have a constant storing the version of your package in some Python module:

.. code:: python

    VERSION = '1.5.0.dev2'

You can do the following instead of hardcoding it:

.. code:: python

    from version_query import predict_version_str

    VERSION = predict_version_str()

This will set the version to release version when you really release a new version,
and it will automatically generate a suitable development version at development/pre-release phase.

When your package is imported while running from inside the repository, such as during development,
the current version number is automatically generated based on:

*   tags
*   current commit SHA
*   index status

in your git repository. Therefore the package can be built and shipped to PyPI based only on status
of the git repository. When there is no git repository (this might be the case at installation time
or at runtime) then version-query relies on metadata generated at packaging time.

That's why, regardless if package is installed from PyPI (from source or wheel distribution)
or cloned from GitHub, the version query will work.

Using at build time
-------------------

This is the way to go if you want to use version-query only as a dependency when building
the package, in such case it's not necessary to to add it to runtime dependencies.

There are many build systems available for Python, and version-query may not be compatible
with all of them. Below are some examples.

setuptools with ``setup.py`` script
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This is a legacy way of building Python packages, but it is still widely used.

In such setup, you just need to add the following to your ``setup.py`` file:

.. code:: python

    import setuptools
    from version_query import predict_version_str


    setuptools.setup(
        ...,
        version=predict_version_str()
    )

If you are already using version-query at runtime in your package to set a constant
(for example ``my_package.VERSION``, please see "Using at runtime" section above for details),
you may instead reuse the same constant in your ``setup.py`` file:

.. code:: python

    import setuptools

    from my_package import VERSION


    setuptools.setup(
        ...,
        version=VERSION
    )

dynamic version attribute in ``pyproject.toml``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

A more modern approach in Python is to use ``pyproject.toml`` for building packages.

Some build systems that use ``pyproject.toml`` support setting the version dynamically
by allowing users to point to an attribute of some module in order to get the version.

One of such packages is setuptools. When using it, one can do the following:

.. code:: toml

    [project]
    # ...
    dynamic = ['version']

    [build-system]
    build-backend = 'setuptools.build_meta'
    requires = [
        'setuptools~=84.2',
        'version-query~=1.8'
    ]

    [tool.setuptools.dynamic]
    version = {attr = 'version_query.local_version.PREDICTED'}

There's also an option to use ``version_query.local_git_version.PREDICTED``, however that depends
on the build happening in a Git repository, and depending on how you build your package,
the build system may copy files to a temporary folder which is not a repository.

Versioning scheme
=================

Version scheme used by version-query is a relaxed mixture of:

*   `Semantic Versioning 2.0.0 <http://semver.org/>`__ and

*   `PEP 440 -- Version Identification and Dependency Specification <https://www.python.org/dev/peps/pep-0440/>`_.

These two rulesets are mostly compatible. When they are not, a more relaxed approach of the two
is used. Details follow.

Version has one of the following forms:

*   ``<release>``
*   ``<release><pre-release>``
*   ``<release>+<local>``
*   ``<release><pre-release>+<local>``

A release version identifier ``<release>`` has one of the following forms:

*   ``<major>``
*   ``<major>.<minor>``
*   ``<major>.<minor>.<patch>``

And the pre-release version identifier ``<pre-release>`` has one of the following forms:

*   ``<pre-type>``
*   ``<pre-type><pre-patch>``
*   ``<pre-separator><pre-type>``
*   ``<pre-separator><pre-patch>``
*   ``<pre-separator><pre-type><pre-patch>``
*   ... and any of these forms can be repeated arbitrary number of times.

And finally the local version identifier ``<local>`` has one of the forms:

*   ``<local-part>``
*   ``<local-part><local-separator><local-part>``
*   ``<local-part><local-separator><local-part><local-separator><local-part>``
*   ... and so on.

Each version component has a meaning and constraints on its contents:

*   ``<major>`` - a non-negative integer, increments when backwards-incompatible changes are made
*   ``<minor>`` - a non-negative integer, increments when backwards-compatible features are added
*   ``<patch>`` - a non-negative integer, increments when backwards-compatible bugfixes are made

*   ``<pre-separator>`` - dot or dash, separates release version information from pre-release
*   ``<pre-type>`` - a string of lower-case alphabetic characters, type of the pre-release
*   ``<pre-patch>`` - a non-negative integer, revision of the pre-release

*   ``<local-part>`` - a sequence of alphanumeric characters, stores arbitrary information
*   ``<local-separator>`` - a dot or dash, separates parts of local version identifier


How exactly the version number is determined
--------------------------------------------

The version-query package has two modes of operation:

*   *query* - only currently available explicit information is used to determine the version number
*   *prediction* - this applies only to determining version number from git repository, and means
    that in addition to explicit version information, git repository status can be used
    to get very fine-grained version number which will be unique for every repository snapshot


Version query from package metadata file
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The metadata file (``PKG-INFO`` or ``metadata.json`` or ``METADATA``) is automatically generated
whenever a Python distribution file is built.
Which one, depends on your method of building, but in any case, the file is then packaged into
distributions, and when uploaded to PyPI that metadata file is used to populate
the package page - therefore all Python packages on PyPI should have it.

Additionally, source code folder of any package using setuptools, in which ``setup.py build``
was executed, contains metadata file -- even if distribution file was not built.

The version identifier is contained verbatim in the metadata file, therefore version query
in this case boils down to simply reading the metadata file.

Information about Python metadata files:

*   `PEP 345 -- Metadata for Python Software Packages 1.2 <https://www.python.org/dev/peps/pep-0345/>`_,
    which replaced `PEP 314 -- Metadata for Python Software Packages v1.1 <https://www.python.org/dev/peps/pep-0314/>`_,
    which in turn replaced `PEP 241 -- Metadata for Python Software Packages <https://www.python.org/dev/peps/pep-0241/>`_.
    According to PEP 345, version of package should conform to what has been defined in PEP 440.

*   `PEP 566 -- Metadata for Python Software Packages 2.1 <https://www.python.org/dev/peps/pep-0566/>`_
    which replaced the PEP 345. This new standard doesn't however modify the version handling
    in any way other than ensuring that requirements specification conforms with PEP 508,
    which is not related to Python package version querying.


Version query from git repository
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The version number is equal to the version contained in the most recent version tag.

Version tags
````````````

Any git tag that is a valid version (matching the rules above) is considered a version tag.
Version number can be prefixed with ``v`` or ``ver``. Other tags are ignored.

Examples of valid version tags:

*   ``v1.0``
*   ``v0.16.0``
*   ``v1.0.dev3``
*   ``ver0.5.1-4.0.0+gita1de3012``
*   ``42.0``
*   ``3.14-15``


Most recent version tag
```````````````````````

The most recent tag is found based on repository history and version precedence.

Search for version tags starts from current commit, and goes backwards in history (towards initial
commit). Therefore, commits after current one as well as not-merged branches are ignored in the
version tag search.

If there are several version tags on one commit, then highest version number is used.

If there are version tags on several merged branches, then the highest version number is used.

If there are no version tags in the repository, you'll get an error - so version cannot be queried
from git repository without any version tags.

But in such case, version can still be *predicted*, as described below.


Version prediction from git repository
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In version prediction mode, first of all, a most recent version tag is found, as above.
If there are no version tags in the repo, then the initial commit is assumed to have tag
``v0.1.0.dev0``.

Then, the new commits since the most recent version tag are counted.
Then, the repository index status is queried. All the results are combined to form
the predicted version number. Procedure is described below in detail.


Counting new commits
````````````````````

If after the commit with the most recent tag there are any new commits, a suffix ``.dev#``
is appended to the version identifier, where ``#`` is the number of commits between
the current commit and the most recent version tag.

Additionally, the ``<patch>`` version component is incremented by ``1``.

Additionally, a plus (``+``) character, word ``git`` and the first 8 characters of SHA
of the latest commit are appended to version identifier, e.g. ``+gita3014fe0``.


Repository index status
```````````````````````

Additionally, if there are any uncommitted changes in the repository (i.e. the repo is *dirty*),
the suffix ``.dirty`` followed by current date and time in format ``YYYYMMDDhhmmss`` are appended
to the identifier.

Example of how the final version identifier looks like, depending on various conditions
of the repository:

*   Most recent version tag is ``v0.4.5``, there were 2 commits since,
    latest having SHA starting with ``812f12ea``.
    Version identifier will be ``0.4.6.dev2+git812f12ea``.

*   Most recent version tag is ``ver6.0``, and there was 1 commit since
    having SHA starting with ``e10ac365``.
    Version identifier will be ``6.0.1.dev1+gite10ac365``.

*   Most recent version tag is ``v9``, there were 40 commit since,
    latest having SHA starting with ``1ad22355``, the repository has uncommitted changes and
    version was queried at 19:52.20, 8th June 2017.
    the result is ``9.0.1.dev40+git1ad22355.dirty20170608195220``.


How exactly version numbers are compared
----------------------------------------

The base specification of the comparison scheme is:

*   `PEP 508 -- Dependency specification for Python Software Packages <https://www.python.org/dev/peps/pep-0508/>`_ as well as

*   `Semantic Versioning 2.0.0 <http://semver.org/>`__.

With the notable difference to both that all version components are taken into account when
establishing version precedence.

When being compared, ``<major>``, ``<minor>`` and ``<patch>`` are assumed equal to ``0`` if they
are not present. In ``<pre-release>``, the ``<pre-patch>`` is assumed to be ``0`` if not present.

Examples of comparison results:

*   ``0.3-4.4-2.9`` < ``0.3-4.4-2.10``
*   ``0.3dev`` < ``0.3dev1``
*   ``0.3rc2`` < ``0.3``
*   ``0.3`` < ``0.3-2``
*   ``1.0.0`` < ``1.0.0+blahblah``
*   ``1.0.0+aa`` < ``1.0.0+aaa``
*   ``1.0.0`` = ``1.0.0``
*   ``1`` = ``1.0.0``
*   ``1.0`` = ``1.0.0.0``
*   ``1.0.0-0.0.DEV42`` = ``1.0.0.0.0.dev42``


How exactly version number is incremented
-----------------------------------------

Some version components have assumed value ``0`` if they are not present, please see section above
for details.

Incrementing any version component clears all existing following components.

Examples of how version is incremented:

*   for ``1.5``, incrementing ``<major>`` results in ``2.0``;
*   for ``1.5.1-2.4``, ``<minor>`` ++ results in ``1.6``;
*   ``1.5.1-2.4``, ``<patch>`` ++, ``1.5.2``;
*   ``1.5.1``, ``<major>`` += 3, ``4.0.0``.


API details
===========

All functionality mentioned below is considered as the public API. Other functionality may change
without notice.


Main API
--------

.. code:: python

    import version_query

    version_str = version_query.query_version_str()

The version-query package will query the version string while operating in *query* mode.

.. code:: python

    version_str = version_query.predict_version_str()

The version-query package will infer the version string while operating in *prediction* mode.

.. code:: python

    version = version_query.Version(1, 0, 4)
    version = version_query.Version(major=1, patch=4)
    version = version_query.Version.from_str('1.0.4')

The Version class is used internally by version-query, but it can be also used explicitly.

.. code:: python

    import packaging.version
    version = version_query.Version.from_py_version(packaging.version.Version())
    version.to_py_version()

    import semver
    version = version_query.Version.from_sem_version(semver.VersionInfo())
    version.to_sem_version()

Also, Version class interoperates with ``packaging`` and ``semver`` packages as well as selected
built-in types.

.. code:: python

    assert version_query.Version(1, 0, 4).increment(version_query.VersionComponent.Patch, 2) \
        == version_query.Version.from_str('1.0.6')
    assert version_query.Version.from_str('1.0.4') < version_query.Version.from_str('2.0.0')

The Version objects are mutable, hashable and comparable.

.. code:: python

    version = version_query.query_folder(pathlib.Path('/my/project'), search_parent_directories=False)
    version = version_query.predict_git_repo(pathlib.Path('/my/git/versioned/project/subdir'), True)
    version = version_query.query_caller(stack_level=1)
    version = version_query.predict_caller(2)

Version object can be obtained for any supported path, as well as for any Python code
currently being executed -- as long as it is located in a supported location.


Command-line interface
----------------------

.. code:: bash

    python3 -m version_query --help
    python3 -m version_query /my/project -p

.. code:: python

    version_query.__main__.main(args=['--help'])
    version_query.__main__.main(args=['/my/project', '-p'])

Version query can be also used as a command-line script, with the entry point also accessible
as ``version_query.__main__.main`` from within Python.


Utility functions
-----------------

.. code:: python

    assert version_query.git_query.preprocess_git_version_tag('v1.0.4') == '1.0.4'
    assert version_query.git_query.preprocess_git_version_tag('ver1.0.4') == '1.0.4'
    assert version_query.git_query.preprocess_git_version_tag('1.0.4') == '1.0.4'

Remove ``v`` and ``ver`` prefix from a given string, and preform very crude checking whether
the tag is probably a version tag.


Limitations
===========

Either git repository or metadata file must be present for version-query to work. When, for example,
zipped version of repository is downloaded from GitHub, the resulting archive contains neither
metadata files nor repository data.

Additionally, even if git repository is present, version-query may fail if repo has unexpected format, such as:

*   Shallow clones. This is typically seen in CI/CD pipelines which may in many cases clone repositories
    without git history. For example, in case of ``actions/checkout`` on GitHub/Forgejo actions,
    please add ``fetch-depth: 0``. Without it, version-query can either fail to work at all,
    or produce incorrect results.

    .. code:: yaml

        - uses: actions/checkout@...
          with:
            fetch-depth: 0

*   Bare repositories. It is technically possible run version-query inside bare repositories, but
    such repositories are not supported. Bare repositories don't have a working tree so there's
    no current version to be determined. However, such repositories still have ``HEAD`` reference,
    so version-query is able to say what would be the current commit if the repository was checked out.
    Unless you are sure about your bare repository configuration, the results from
    version-query may not make much sense to you.

The implementation is largely interoperable with Python versioning, but not fully. The differences
are small, but depending on your use case you may run into them. To highlight some examples:

*   PEP 440 versions are subject to normalisation, version-query versions are not.

    .. code:: python

        import packaging.version
        import version_query

        packaging.version.Version('1.0b1')  # 1.0b1
        packaging.version.Version('1.0beta1')  # normalised to 1.0b1
        packaging.version.Version('1.0.beta1')  # also normalised to 1.0b1
        version_query.Version.from_str('1.0b1').to_tuple()  # (1, 0, None, None, 'b', 1)
        version_query.Version.from_str('1.0beta1').to_tuple()  # (1, 0, None, None, 'beta', 1)
        version_query.Version.from_str('1.0.beta1').to_tuple()  # (1, 0, None, '.', 'beta', 1)

*   PEP 440 post-releases (``.post``) are treated as pre-releases by version-query. This suffix has
    special meaning in Python and puts such version after the corresponding release. In version-query,
    every suffix is allowed and all text suffixes are treated as pre-releases, therefore a post-release
    using such suffix is put before the corresponding release.

    .. code:: python

        packaging.version.Version('1.2.3.post1') > packaging.version.Version('1.2.3')  # True
        version_query.Version.from_str('1.2.3.post1') > version_query.Version.from_str('1.2.3')  # False

    However, if a pre-release segment without any text is used, it is considered as normal release,
    and is put after the corresponding release. Incidentally, in PEP 440 a segment with just a dash
    (``-``) is considered as a post release, and normalised to a post-release. Therefore one can use
    post releases and have them ordered correctly by version query as follows:

    .. code:: python

        packaging.version.Version('1.2.3-1')  #  normalised to 1.2.3.post1
        version_query.Version.from_str('1.2.3-1') > version_query.Version.from_str('1.2.3')  # True

*   Although version-query supports arbitrary number of pre-release segments and is quite forgiving
    about their format, PEP 440 puts strict limitations on them.

    In Python at most one of alpha ``a`` / beta ``b`` / release candidate ``rc`` suffixes can be used.

    .. code:: python

        packaging.version.Version('1.0a1b2')  # error
        version_query.Version.from_str('1.0a1b2')  # OK

    Also, PEP 440 defines strict conditions on the format of pre-release segments. Arbitrary pre-release
    names such as ``prealpha`` or ``GA`` or others are not allowed.

    .. code:: python

        packaging.version.Version('1.0.prealpha1')  # error
        version_query.Version.from_str('1.0.prealpha1')  # OK

*   PEP 440 epoch (``!``) is not supported by version-query.

    .. code:: python

        version_query.Version.from_str('1!1.0')  # error
        packaging.version.Version('1!1.0')  # OK

    As a side note, as of January 2026
    `latest Python specification on version specifiers <https://packaging.python.org/en/latest/specifications/version-specifiers/#version-epochs>`_
    discourages use of epochs, but still they are allowed.

Querying or predicting versions might feel a bit slow when attempting to find a version tag
in a git repository with a very large history and no version tags. It is designed towards packages
with relatively short release cycles. Performance issues were only seen in benchmarks and
never reported (yet) by any actual user, but if you notice any slowdowns, please submit
`an issue <https://github.com/mbdevpl/ingit/issues/new/choose>`_.

Despite above limitations, version-query itself (as well as growing number of other packages) are
using version-query without any issues.


Requirements
============

Python version 3.11 or later.

Dependencies are listed in `<pyproject.toml>`_.

Tested on Linux, macOS and Windows.
