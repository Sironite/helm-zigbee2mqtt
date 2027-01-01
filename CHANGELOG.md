# Changelog

## [1.8.0](https://github.com/Sironite/helm-zigbee2mqtt/compare/zigbee2mqtt-v1.7.0...zigbee2mqtt-v1.8.0) (2027-01-01)


### Features

* pin the default image to its digest ([#18](https://github.com/Sironite/helm-zigbee2mqtt/issues/18)) ([cd4243e](https://github.com/Sironite/helm-zigbee2mqtt/commit/cd4243e7b51df07befb696b276bef2134b81b140))

## [1.7.0](https://github.com/Sironite/helm-zigbee2mqtt/compare/zigbee2mqtt-v1.6.0...zigbee2mqtt-v1.7.0) (2027-01-01)


### Features

* **deps:** update koenkk/zigbee2mqtt docker tag to v2.15.0 ([#16](https://github.com/Sironite/helm-zigbee2mqtt/issues/16)) ([304c53f](https://github.com/Sironite/helm-zigbee2mqtt/commit/304c53fd561ba7f7b53b1c2470c931a108f60ab2))

## [1.6.0](https://github.com/Sironite/helm-zigbee2mqtt/compare/zigbee2mqtt-v1.5.0...zigbee2mqtt-v1.6.0) (2026-12-30)


### Features

* **deps:** update ghcr.io/goauthentik/proxy docker tag to v2026.11.1 ([#12](https://github.com/Sironite/helm-zigbee2mqtt/issues/12)) ([345aaa4](https://github.com/Sironite/helm-zigbee2mqtt/commit/345aaa413d91100e9eee2adab5c02396c7844b65))


### Bug Fixes

* **deps:** update koenkk/zigbee2mqtt docker tag to v2.14.4 ([#11](https://github.com/Sironite/helm-zigbee2mqtt/issues/11)) ([4a9d356](https://github.com/Sironite/helm-zigbee2mqtt/commit/4a9d356cd06824b349a1761bcf87274da9ee8e63))

## [1.5.0](https://github.com/Sironite/helm-zigbee2mqtt/compare/zigbee2mqtt-v1.4.2...zigbee2mqtt-v1.5.0) (2026-12-18)


### Features

* copyToData flag to keep an external secret out of /app/data ([#9](https://github.com/Sironite/helm-zigbee2mqtt/issues/9)) ([eebaca3](https://github.com/Sironite/helm-zigbee2mqtt/commit/eebaca350536dd91f3c34a342507b19896e58508))

## [1.4.2](https://github.com/Sironite/helm-zigbee2mqtt/compare/zigbee2mqtt-v1.4.1...zigbee2mqtt-v1.4.2) (2026-09-05)


### Bug Fixes

* merge namespaceLabels into PSS labels instead of duplicating keys ([31f6f52](https://github.com/Sironite/helm-zigbee2mqtt/commit/31f6f52d881bc57da86a031bc382e0ea6669bed3)), closes [#6](https://github.com/Sironite/helm-zigbee2mqtt/issues/6)

## [1.4.1](https://github.com/Sironite/helm-zigbee2mqtt/compare/zigbee2mqtt-v1.4.0...zigbee2mqtt-v1.4.1) (2026-07-27)


### Bug Fixes

* **deps:** bump zigbee2mqtt to 2.12.1 ([166ee0c](https://github.com/Sironite/helm-zigbee2mqtt/commit/166ee0caa13cf8199746c2b8b3f535bc1736ab7b))

## [1.4.0](https://github.com/Sironite/helm-zigbee2mqtt/compare/zigbee2mqtt-v1.3.1...zigbee2mqtt-v1.4.0) (2026-06-28)


### Features

* add authentikOutpost support for Zigbee2MQTT frontend SSO ([7818333](https://github.com/Sironite/helm-zigbee2mqtt/commit/781833332cadb84c6e15d1efa8bfcd36bd7b6eb9))
* add config.existingSecret and config.existingConfigMap support ([4b6b7b8](https://github.com/Sironite/helm-zigbee2mqtt/commit/4b6b7b81f7ab35163802411d5196f06e7a260865))
* initial release of zigbee2mqtt Helm chart ([abf4e33](https://github.com/Sironite/helm-zigbee2mqtt/commit/abf4e338bfde9bc6c8ca71f199655d9dd20ddbce))


### Bug Fixes

* copy config via init container so zigbee2mqtt can write to data dir ([5de82b7](https://github.com/Sironite/helm-zigbee2mqtt/commit/5de82b7615eca644559ea86b5cc9bfd2062a1457))
* rename PVC template from data to data-volume for upgrade compatibility ([8038a6b](https://github.com/Sironite/helm-zigbee2mqtt/commit/8038a6b31612a6b0e003eb6462a83f5dd93a8388))


### Reverts

* undo PVC rename, chart stays generic ([4067937](https://github.com/Sironite/helm-zigbee2mqtt/commit/40679378369f338db53c4e4a847dd8749de613e5))

## [1.3.0](https://github.com/Sironite/helm-zigbee2mqtt/compare/zigbee2mqtt-v1.2.1...zigbee2mqtt-v1.3.0) (2026-06-28)


### Features

* add authentikOutpost support for Zigbee2MQTT frontend SSO ([7818333](https://github.com/Sironite/helm-zigbee2mqtt/commit/781833332cadb84c6e15d1efa8bfcd36bd7b6eb9))

## [1.2.1](https://github.com/Sironite/helm-zigbee2mqtt/compare/zigbee2mqtt-v1.2.0...zigbee2mqtt-v1.2.1) (2026-06-23)


### Bug Fixes

* copy config via init container so zigbee2mqtt can write to data dir ([5de82b7](https://github.com/Sironite/helm-zigbee2mqtt/commit/5de82b7615eca644559ea86b5cc9bfd2062a1457))
* rename PVC template from data to data-volume for upgrade compatibility ([8038a6b](https://github.com/Sironite/helm-zigbee2mqtt/commit/8038a6b31612a6b0e003eb6462a83f5dd93a8388))


### Reverts

* undo PVC rename, chart stays generic ([4067937](https://github.com/Sironite/helm-zigbee2mqtt/commit/40679378369f338db53c4e4a847dd8749de613e5))

## [1.2.0](https://github.com/Sironite/helm-zigbee2mqtt/compare/zigbee2mqtt-v1.1.0...zigbee2mqtt-v1.2.0) (2026-06-23)


### Features

* add config.existingSecret and config.existingConfigMap support ([4b6b7b8](https://github.com/Sironite/helm-zigbee2mqtt/commit/4b6b7b81f7ab35163802411d5196f06e7a260865))

## [1.1.0](https://github.com/Sironite/helm-zigbee2mqtt/compare/zigbee2mqtt-v1.0.0...zigbee2mqtt-v1.1.0) (2026-06-23)


### Features

* initial release of zigbee2mqtt Helm chart ([abf4e33](https://github.com/Sironite/helm-zigbee2mqtt/commit/abf4e338bfde9bc6c8ca71f199655d9dd20ddbce))

## [1.0.0](https://github.com/Sironite/helm-zigbee2mqtt/releases/tag/zigbee2mqtt-v1.0.0) (2026-06-23)


### Features

* Initial release
