This document shows the important major steps in the Zikula roadmap.

Please read [this roadmap doc](https://github.com/zikula/core/blob/master/ROADMAP.md), too.

## Core 3.0

Expected release: TBD

Standards:

- [x] Symfony 5.x
- [x] Twig 3.x
- [x] Bootstrap 4.4.1
- [x] FontAwesome 5.12.0
- [x] jQuery 3.4.1
- [x] require PHP >= 7.2.5

New features:

- _unknown_

## Core 2.0

EOL November 2019 - last release was [2.0.15](https://github.com/zikula/core/releases/tag/2.0.15).

Standards:

- [x] removal of all 1.x Backward-compatibility
  - [x] remove Prototype/Scriptaculous
  - [x] remove Doctrine 1
  - [x] remove Smarty
  - [x] remove DBUtil/DBObject
  - [x] remove FormLib
- [x] Symfony 3.3
- [x] jQuery 2.1 (jQueryUI 1.12)
- [x] Bootstrap 3
- [x] FontAwesome 4.7
- [x] require PHP >= 5.5.9
- [x] move all extensions to PSR-4, remove support for PSR-0 ([#2424](https://github.com/zikula/core/issues/2424))
- [x] remove icon images and replace with font-awesome icons

New features:

- [x] fully implement Twig ([#1753](https://github.com/zikula/core/issues/1753))
  - [x] implement Twig theming system
  - [x] fully implement gettext translation in twig templates 
- [x] fully implement Symfony Forms ([#2034](https://github.com/zikula/core/issues/2034))
- [x] replace static Util classes with services accessible from container.

## Core 1.5 LTS

EOL December 2018 - last release was [1.5.9](https://github.com/zikula/core/releases/tag/1.5.9).

- Maintains BC with 1.3 and 1.4 as much as possible.
- Maintains feature parity with Core-2.0.x as much as possible.
- Full integration of Symfony 2.8.x

## Core 1.4

EOL February 2017 - last release was [1.4.6](https://github.com/zikula/core/releases/tag/1.4.6).

Standards:

- [x] maintain BC with 1.3.x

New features:

- [x] Basic integration of Symfony
  - [x] Symfony routing
  - [x] Symfony events
  - [x] Full Doctrine integration
  - [x] Gettext Translation integration
- [x] Namespaced extensions (psr-0 & psr-4)
- [x] Integration of Composer and use of dependencies
- [x] add hidden panel admin interface

## Core 1.3

EOL January 2017 - last release was [1.3.12](https://github.com/zikula/core/releases/tag/1.3.12).
