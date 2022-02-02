We always support the [versions of Python supported upstream](https://devguide.python.org/#status-of-python-branches). Python also has an annual release cadence. That means every year we will be adding and removing support for a version of Python.

# Adding Support

## August

- [ ] Update CI to use the RC of the upcoming release as the newest version we support.
- [ ] Announce support.

## October

- [ ] Announce support (again) for the newest version of Python.


# Dropping Support

## October

- [ ] Update CI for the oldest version we support.
- [ ] Update code in the extension to use more modern practices (e.g. [pyupgrade](https://pypi.org/project/pyupgrade/))