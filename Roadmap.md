General Goals
-------------

  - Maintenance releases every 3-5 months 
  - LTS releases last at least 2 years

Core 1.3 LTS 
------------
EOL 2015

1.3.9 security release for the Core 1.3.x series.

Core 1.4
--------
EOL TBD

Standards:
- [x] maintain BC with 1.3.x

New Features:
- [x] Basic integration of Symfony
  - [x] Symfony routing
  - [x] Symfony events
  - [x] Full Doctrine integration
- [x] Namespaced extensions (psr-0 & psr-4)
- [x] Integration of Composer and use of dependencies


Core 2.0
--------
EOL TDB

Standards:
- [ ] removal of all 1.x Backward-compatibility
  - [ ] remove Prototype/Scriptaculous
  - [ ] remove Doctrine 1
  - [ ] remove Smarty
  - [ ] remove DBUtil
- [ ] upgrade to Symfony 2.7 or 3.0 ([#2398](https://github.com/zikula/core/issues/2398))
- [ ] upgrade to latest LTS jQuery
- [ ] upgrade to latest LTS bootstrap
- [ ] upgrade to latest LTS Font-Awesome
- [ ] require PHP 5.4+
- [ ] move all extensions to PSR-4

New Features:
- [ ] fully implement Twig ([#1753](https://github.com/zikula/core/issues/1753))
  - [ ] implement Twig theming system
- [ ] fully implement Symfony Forms ([#2034](https://github.com/zikula/core/issues/2034))
- [ ] implement better asset dependency management ([#1832](https://github.com/zikula/core/issues/1832))
- [ ] implement namespaced plugin architecture ([#1948](https://github.com/zikula/core/issues/1948))
- [ ] replace static Util classes with services accessible from container.
- [ ] further modularize code, e.g. move all Entities to respective modules.
- [ ] add hidden panel admin interface