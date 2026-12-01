Changelog for collective.beaker
===============================

2.0.1 (unreleased)
------------------

- Nothing changed yet.


2.0.0 (2026-12-01)
------------------

- Try to avoid an error when connection with external backend is broken (e.g. memcached)
  [mpeeters]

- Use `implementer` instead of `implements`
  [mpeeters]

- Code cleanup: pep8, pyflakes, check-manifest.  [maurits]

- Moved code to https://github.com/collective/collective.beaker
  [maurits]

- Fix issue where cookie values are urlencoded by Zope
  but not decoded before passing to Beaker.
  [davisagli]

- Translate HttpOnly cookie flag to correct spelling for Zope.
  [davisagli]

- Add Plone 6 / Python 3 compatibility, drop Plone 4 & 5 / Python 2.
  [laulaz]

- Plone 6.2 only: switched to PEP 420 native namespace packages and dropped
  support for Python 3.10, based on the work started by @laulaz on `plone6.1`.
  [laulaz, chris-adam]

- Added plone.meta configuration (tox, pre-commit, GitHub Actions).
  [chris-adam]


1.0b3 (2011-05-11)
------------------

- fixed spelling issue in setup.py
  [ajung]


1.0b2 (2010-01-23)
------------------

- Fix support for signed cookies (the ``secret`` parameter) in sessions.
  [optilude]

- Provide better testing tools and more resilient test setup.
  [optilude]

- Make the ZCML directive more resilient to configurations where there is
  no product_config. This can happen in test setup, for example.
  [optilude]


1.0b1 (2009-12-10)
------------------

- Initial release
  [optilude]
