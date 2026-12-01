# pypuppetdb

[![PyPI Version](https://img.shields.io/pypi/v/pypuppetdb)](https://pypi.org/project/pypuppetdb/)
[![PyPI - Python Version](https://img.shields.io/pypi/pyversions/pypuppetdb)](https://pypi.org/project/pypuppetdb/)
[![PyPI Downloads](https://img.shields.io/pypi/dm/pypuppetdb)](https://pypi.org/project/pypuppetdb/)
![Tests Status](https://github.com/voxpupuli/pypuppetdb/workflows/tests%20(unit)/badge.svg)
[![codecov](https://codecov.io/gh/voxpupuli/pypuppetdb/branch/master/graph/badge.svg?token=mOOj805A15)](https://codecov.io/gh/voxpupuli/pypuppetdb)
[![Documentation Status](https://readthedocs.org/projects/pypuppetdb/badge/?version=latest)](https://pypuppetdb.readthedocs.io/en/latest/?badge=latest)
[![By Voxpupuli](https://img.shields.io/badge/by-Vox%20Pupuli%20%F0%9F%A6%8A-ef902f.svg)](https://voxpupuli.org)

This library is a thin wrapper around the REST API providing some
convenience functions and objects to request and hold data from
PuppetDB.

## Requirements

* PuppetDB 5.2 or newer
* Python 3.12 or newer

(For support of the older PuppetDB or Python versions please check previous library version.)

## Python support

pypuppetdb supports Python 3.12 and newer, and CI tests every supported version. Versions are dropped when CPython marks them end-of-life; Python 3.9 and 3.10 are end-of-life and were dropped in 4.0.0. Use pypuppetdb 3.2.0 on Python 3.7-3.11.

## Installation

You can install this package from PyPI with:

```bash
pip install pypuppetdb
```

## Documentation

The [user guide, API reference and a developer guide is available on Read the Docs](https://pypuppetdb.readthedocs.io/en/latest/).

## Getting Help

For bug reports you can file an
[issue](https://github.com/voxpupuli/pypuppetdb/issues). If you need
help with something feel free to pop by \#voxpupuli or the \#puppetboard on
[Freenode](https://freenode.net) or [Vox Pupuli on Slack](https://puppetcommunity.slack.com/messages/voxpupuli/).

## Contributing

Please see the [contribution guide here](https://github.com/voxpupuli/pypuppetdb/blob/master/CONTRIBUTING.md).

## License

This project is licensed under the [Apache v2.0 License](https://github.com/voxpupuli/pypuppetdb/blob/master/LICENSE).

## Making a new release

* set a GitHub token as environment variable: `export CHANGELOG_GITHUB_TOKEN=github_pat_...`
* Install changelog generator dependencies: `bundle config set --local with release; bundle install`
* Set a new version in `pyproject.toml`
* run `bundle exec rake changelog`
* Read the diff in CHANGELOG.md, maybe adjust the version and run the generator again, open a PR
* Rebase on `master` and run `bundle exec rake changelog` again right before merging, so dependency updates merged in the meantime are included
* Get a review, merge it
* Create a matching tag for the new version, without a `v` prefix, push the tag
* CI will publish to PyPI
