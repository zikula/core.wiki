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
  - [x] Gettext Translation integration
- [x] Namespaced extensions (psr-0 & psr-4)
- [x] Integration of Composer and use of dependencies
- [x] add hidden panel admin interface

Core 2.0
--------
EOL TDB

Standards:
- [ ] removal of all 1.x Backward-compatibility
  - [ ] remove Prototype/Scriptaculous
  - [ ] remove Doctrine 1
  - [ ] remove Smarty
  - [ ] remove DBUtil/DBObject
  - [ ] remove FormLib
- [ ] upgrade to Symfony 2.8 or 3.0 ([#2398](https://github.com/zikula/core/issues/2398))
  - [ ] upgrade to Doctrine 2.5+
- [ ] upgrade to latest LTS jQuery
- [ ] upgrade to latest LTS bootstrap
- [ ] upgrade to latest LTS Font-Awesome
- [ ] require (at least) PHP >= 5.4 (http://php.net/eol.php) _probably php >= 5.5_
    - PHP 5.4 is EOL (including security updates) as of 14 Sept 2015 (http://php.net/supported-versions.php)
    - requires research on service providers and their installation base
- [ ] move all extensions to PSR-4, remove support for PSR-0 ([#2424](https://github.com/zikula/core/issues/2424))
- [ ] remove icon images and replace with font-awesome icons

New Features:
- [ ] fully implement Twig ([#1753](https://github.com/zikula/core/issues/1753))
  - [ ] implement Twig theming system
  - [ ] fully implement gettext translation in twig templates 
- [ ] fully implement Symfony Forms ([#2034](https://github.com/zikula/core/issues/2034))
- [ ] implement better asset dependency management ([#1832](https://github.com/zikula/core/issues/1832))
- [ ] implement namespaced plugin architecture ([#1948](https://github.com/zikula/core/issues/1948))
- [ ] replace static Util classes with services accessible from container.
- [ ] further modularize code, e.g. move all Entities to respective modules.