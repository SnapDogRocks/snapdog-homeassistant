# Changelog

## [0.6.1](https://github.com/SnapDogRocks/snapdog-homeassistant/compare/v0.6.0...v0.6.1) (2026-12-19)


### Bug Fixes

* **entity:** pass via_device_id to the DeviceInfo constructor ([#48](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/48)) ([eb1e661](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/eb1e66111f490730e3fa902b57e137e4a5b560c6))

## [0.6.0](https://github.com/SnapDogRocks/snapdog-homeassistant/compare/v0.5.0...v0.6.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* **presence:** binary_sensor `<zone>_presence` no longer exists.

### Features

* **presence:** choose a Home Assistant presence sensor per zone ([#35](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/35)) ([e21bc65](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/e21bc6556409b8906305c78e1a495d034df9e045))

## [0.5.0](https://github.com/SnapDogRocks/snapdog-homeassistant/compare/v0.4.0...v0.5.0) (2026-11-15)


### Features

* **server:** add version, counts, update and KNX programming mode entities ([#33](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/33)) ([8069033](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/80690339ec3ad6c63402fd2fbcd69de310309c82))

## [0.4.0](https://github.com/SnapDogRocks/snapdog-homeassistant/compare/v0.3.1...v0.4.0) (2026-11-15)


### Features

* **zones:** add playback error event, playlist buttons, diagnostics and equalizer actions ([#32](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/32)) ([131d05a](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/131d05a87ea59ff6da1e7a9e05f22c06f887571c))
* **zones:** add presence and equalizer entities ([#30](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/30)) ([3e29b8b](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/3e29b8b913f79535f246f48143ca1d9b6bcad56f))

## [0.3.1](https://github.com/SnapDogRocks/snapdog-homeassistant/compare/v0.3.0...v0.3.1) (2026-11-14)


### Bug Fixes

* **config:** keep the address a user chose when a server announces itself ([#28](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/28)) ([e836bdd](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/e836bddd2c9b5fe015b1413974682bc2633762da))

## [0.3.0](https://github.com/SnapDogRocks/snapdog-homeassistant/compare/v0.2.0...v0.3.0) (2026-11-12)


### Features

* add the clients as devices with volume, mute, latency, zone, equalizer and speaker ([#26](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/26)) ([38f2fb8](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/38f2fb8947392922131fd2127aa4fb9580358de1))
* follow latency, name, sample rate, equalizer and speaker from the events ([#27](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/27)) ([ebc8dcb](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/ebc8dcb4609d7dd5dee8c2e2a89d4cb5a054cf5c))
* warn when zones moved to another position in the configuration ([#24](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/24)) ([79c408a](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/79c408ab4c912a45e7fc6d11be71add70c78e06b))

## [0.2.0](https://github.com/SnapDogRocks/snapdog-homeassistant/compare/v0.1.0...v0.2.0) (2026-11-07)


### Features

* manage the playlists of the media server with actions ([#21](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/21)) ([4c70bbe](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/4c70bbe712260bdd273b47537f5c4ee7e82b102a))
* search the media of the server ([#17](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/17)) ([f3e0a08](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/f3e0a08d922cdacab38907d6bb4d172b6eee22fa))
* show covers in the media browser and in search results ([#19](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/19)) ([43b28e4](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/43b28e42dc1d68b22e1f144f2bd49ed572eb1198))
* show the cover of the track on air as the entity picture ([#20](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/20)) ([7e82b2c](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/7e82b2c792e524b99792e169e25149f3cfea0bf7))

## [0.1.0](https://github.com/SnapDogRocks/snapdog-homeassistant/compare/v0.1.0...v0.1.0) (2026-11-03)


### ⚠ BREAKING CHANGES

* show an app name only for AirPlay and Spotify ([#13](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/13))

### Features

* add the SnapDog integration with a media player per zone ([e72c4f5](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/e72c4f54e5b540e1b8872189586bf31150a06525))
* browse and play the playlists of the server ([#11](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/11)) ([d0611e7](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/d0611e775d20dd650da5e38d761e0ec96989d84a))
* show an app name only for AirPlay and Spotify ([#13](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/13)) ([946a5bd](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/946a5bd8c0805973796d7bff2027cc0e4a7588fd))
* translate the integration into six more languages ([#2](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/2)) ([32f0584](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/32f0584fb6b0dd88c2b4d3ab2c5d2804423bace5))


### Bug Fixes

* add the brand images and audit the runtime dependencies ([#1](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/1)) ([7c4f484](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/7c4f4841a29a27f30f2e16ba66d27c244d819cd0))
* restore the commit hygiene and CI success jobs ([#4](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/4)) ([26167da](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/26167daac85256560e0ea67ab23e799f703e6223))
* show the source by its name instead of the server's identifier ([#6](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/6)) ([efb80aa](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/efb80aa1dd6a17d3f35fd6067787f364a16c35cf))


### Documentation

* shorten the languages row in the README ([#5](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/5)) ([9bdc33c](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/9bdc33cf26a08735cd8407ca9c99dd84cf8e94dd))

## 0.1.0 (2026-11-01)


### Features

* add the SnapDog integration with a media player per zone ([e72c4f5](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/e72c4f54e5b540e1b8872189586bf31150a06525))
* translate the integration into six more languages ([#2](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/2)) ([32f0584](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/32f0584fb6b0dd88c2b4d3ab2c5d2804423bace5))


### Bug Fixes

* add the brand images and audit the runtime dependencies ([#1](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/1)) ([7c4f484](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/7c4f4841a29a27f30f2e16ba66d27c244d819cd0))
* restore the commit hygiene and CI success jobs ([#4](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/4)) ([26167da](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/26167daac85256560e0ea67ab23e799f703e6223))


### Documentation

* shorten the languages row in the README ([#5](https://github.com/SnapDogRocks/snapdog-homeassistant/issues/5)) ([9bdc33c](https://github.com/SnapDogRocks/snapdog-homeassistant/commit/9bdc33cf26a08735cd8407ca9c99dd84cf8e94dd))
