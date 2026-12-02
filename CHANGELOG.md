# Changelog

## [2.1.0](https://github.com/2060-io/didcomm-mediator/compare/v2.0.0...v2.1.0) (2026-12-02)


### Features

* bump credo-ts and askar ([#78](https://github.com/2060-io/didcomm-mediator/issues/78)) ([7980f92](https://github.com/2060-io/didcomm-mediator/commit/7980f92229873250aca63d185b91199d358ca4d8))
* bump credo-ts version ([#71](https://github.com/2060-io/didcomm-mediator/issues/71)) ([5cefe0c](https://github.com/2060-io/didcomm-mediator/commit/5cefe0c63bfffe0e05fb2ed4a9e4a98b138a4a0e))
* bump to latest credo-ts 0.8 alpha ([#74](https://github.com/2060-io/didcomm-mediator/issues/74)) ([0f400d3](https://github.com/2060-io/didcomm-mediator/commit/0f400d3f89c7fda68acfe7c546fe0e2d4148dedc))


### Bug Fixes

* answer 503 until startup is complete and catch route errors ([#75](https://github.com/2060-io/didcomm-mediator/issues/75)) ([ce91ebc](https://github.com/2060-io/didcomm-mediator/commit/ce91ebcd99e67561b199d437950a19b4f848d2e0))
* answer keylist updates that add an X25519 did:key ([#76](https://github.com/2060-io/didcomm-mediator/issues/76)) ([dab5010](https://github.com/2060-io/didcomm-mediator/commit/dab501017f13655116d2595d4b92baf783ab78ff))
* get short urls base from did:webvh ([#77](https://github.com/2060-io/didcomm-mediator/issues/77)) ([5a2a395](https://github.com/2060-io/didcomm-mediator/commit/5a2a39507e4e40f197fda1440716c209d98672c2))
* remove leftovers for mpr config ([75ed756](https://github.com/2060-io/didcomm-mediator/commit/75ed756457313a825d99e04ebdcb1b9f191d5f43))

## [2.0.0](https://github.com/2060-io/didcomm-mediator/compare/v1.4.1...v2.0.0) (2026-10-28)


### ⚠ BREAKING CHANGES

* bump to 2.0.0 to align unstable and stable release channels
* support DIDComm V2, Mediation Coordination V2 and Message Pickup V3 ([#49](https://github.com/2060-io/didcomm-mediator/issues/49))

### Features

* bump @credo-ts/* to 0.7.1-pr-2704-20260618182855 ([#59](https://github.com/2060-io/didcomm-mediator/issues/59)) ([751e1c7](https://github.com/2060-io/didcomm-mediator/commit/751e1c7c84073f94c53d3618367f026266028451))
* bump credo-ts ([14deaab](https://github.com/2060-io/didcomm-mediator/commit/14deaaba28f65c4741929874f90227dc5ee680f8))
* **push:** platform-aware FCM payloads ([#58](https://github.com/2060-io/didcomm-mediator/issues/58)) ([981b5fd](https://github.com/2060-io/didcomm-mediator/commit/981b5fd51adf24fee9879076b65f2fe9fac69f1c))
* support DIDComm V2, Mediation Coordination V2 and Message Pickup V3 ([#49](https://github.com/2060-io/didcomm-mediator/issues/49)) ([a97041c](https://github.com/2060-io/didcomm-mediator/commit/a97041cc4d6cd8496c4ac9016a721f11246cf9e6))


### Bug Fixes

* bump credo to 0.8.0-pr-2704-20261016160242 and accept DIDComm v2 over HTTP ([#64](https://github.com/2060-io/didcomm-mediator/issues/64)) ([8108731](https://github.com/2060-io/didcomm-mediator/commit/810873129211e1268b347b78978eb2fcfc967d44))
* detect stale keys on DID Document and rebuild if needed ([8d48bb3](https://github.com/2060-io/didcomm-mediator/commit/8d48bb331a988ed65acdcca1ce845ffcf1c8e0ba))
* don't close WebSockets immediately ([15a4d4e](https://github.com/2060-io/didcomm-mediator/commit/15a4d4e9ae4aaaae6525124768018d125ce59e51))
* drop the transport queue patch and finish graceful shutdown ([#65](https://github.com/2060-io/didcomm-mediator/issues/65)) ([c0bf8ad](https://github.com/2060-io/didcomm-mediator/commit/c0bf8ad640ba20abd124b0d27c74c7f56a01e849))
* force keys to load ([72b1670](https://github.com/2060-io/didcomm-mediator/commit/72b16709cd88a6ed0c6b30eb36d4e9d851f9bb19))
* keep live delivery after an HTTP inbound message and tag the did:web alias at creation ([#63](https://github.com/2060-io/didcomm-mediator/issues/63)) ([495904e](https://github.com/2060-io/didcomm-mediator/commit/495904ebf301bec239095457f00f5caa6061eb3d))
* keep live delivery working when a socket fails, stalls or never acks ([#66](https://github.com/2060-io/didcomm-mediator/issues/66)) ([1bace54](https://github.com/2060-io/didcomm-mediator/commit/1bace54102883bb296e05ef64cdb7633451b044d))
* lint errors ([c4fe99c](https://github.com/2060-io/didcomm-mediator/commit/c4fe99c581f769c9c3e97b66392134c47c55b6e0))
* multi-instance live session cleanup ([04cdf55](https://github.com/2060-io/didcomm-mediator/commit/04cdf550ce24ce1b3e253b54ec63a44c4e7cca1d))
* patches in dockerfile ([e97666d](https://github.com/2060-io/didcomm-mediator/commit/e97666dddb8ac514c55b0e8f4913d306513387b8))
* prevent DID log update at startup ([6d2f838](https://github.com/2060-io/didcomm-mediator/commit/6d2f838b33b99c4490e953178c0352816afd7905))
* public DID checking on connection requests ([#53](https://github.com/2060-io/didcomm-mediator/issues/53)) ([b5c8b0f](https://github.com/2060-io/didcomm-mediator/commit/b5c8b0ff8656b29409a033592a685a4f03d39f1b))
* publish Ed25519 keys for DIDComm V1 and accept alternative DIDs ([0c68460](https://github.com/2060-io/didcomm-mediator/commit/0c68460c2900a414ab8a93aeb761568efee59589))
* recreate legacy DID record when upgrading from v1.4 ([#69](https://github.com/2060-io/didcomm-mediator/issues/69)) ([d6e39a3](https://github.com/2060-io/didcomm-mediator/commit/d6e39a37e42c8c908ced51ce79b4ae9f5da54b98))
* replace codefish semantic release by cycjimmy/semantic-release and fix versions ([#61](https://github.com/2060-io/didcomm-mediator/issues/61)) ([b455af7](https://github.com/2060-io/didcomm-mediator/commit/b455af7ff58c27ccf90c7bcb5427663f7842c832))
* revert ci prefix to angular ([7c9402f](https://github.com/2060-io/didcomm-mediator/commit/7c9402fb779266ef6f8479ddd7ebcc5de1e8b83d))
* store DIDComm keys in created DID document ([3a35312](https://github.com/2060-io/didcomm-mediator/commit/3a35312b140824dbf493e41c893b9ac9cdd99171))
* transport queue live sessions cleanup ([#54](https://github.com/2060-io/didcomm-mediator/issues/54)) ([a3ab8f3](https://github.com/2060-io/didcomm-mediator/commit/a3ab8f3366addaa2345e6354177c44c7576987de))
* upgrade credo/didwebvh-ts ([6e090dd](https://github.com/2060-io/didcomm-mediator/commit/6e090dd0add42aea3541a2e686744953fc0c962c))
* use independent X25519 kak for public DID ([#68](https://github.com/2060-io/didcomm-mediator/issues/68)) ([eb870cb](https://github.com/2060-io/didcomm-mediator/commit/eb870cb1ef379b47583e265482130957788e1314))


### Miscellaneous Chores

* trigger major bump ([05126fc](https://github.com/2060-io/didcomm-mediator/commit/05126fc6dd25ccc05900021ba2cba892eebd2670))

## [1.4.1](https://github.com/2060-io/didcomm-mediator/compare/v1.4.0...v1.4.1) (2026-04-07)


### Bug Fixes

* **chart:** allow use from secrets ([#50](https://github.com/2060-io/didcomm-mediator/issues/50)) ([64db3f8](https://github.com/2060-io/didcomm-mediator/commit/64db3f8ac5b0ba68c6fd795c3106dd7eab7a5618))

## [1.4.0](https://github.com/2060-io/didcomm-mediator/compare/v1.3.0...v1.4.0) (2025-12-02)


### Features

* Add integration [@2060](https://github.com/2060).io/credo-ts-didcomm-shorten-url package ([#39](https://github.com/2060-io/didcomm-mediator/issues/39)) ([0ccf976](https://github.com/2060-io/didcomm-mediator/commit/0ccf976cbe193adbd8a0cc6784c18a14a77fd547))
* release updated shorten-url integration ([#43](https://github.com/2060-io/didcomm-mediator/issues/43)) ([d7e6216](https://github.com/2060-io/didcomm-mediator/commit/d7e621682be41c74e8c7243b58c6ec6b7f34066f))
* Upgrade shorten-url package 0.0.11 ([#44](https://github.com/2060-io/didcomm-mediator/issues/44)) ([dced779](https://github.com/2060-io/didcomm-mediator/commit/dced77998781338bc5f933eb4fd808af3e9485e8))


### Bug Fixes

* handle expiration records in seconds and delete if expire ([#41](https://github.com/2060-io/didcomm-mediator/issues/41)) ([e4c18ef](https://github.com/2060-io/didcomm-mediator/commit/e4c18efbfb396a448c02d1bf496b95f25175a6d8))

## [1.3.0](https://github.com/2060-io/didcomm-mediator/compare/v1.2.1...v1.3.0) (2025-07-16)


### Features

* Update message pickup repository postgres 0.0.15 ([#34](https://github.com/2060-io/didcomm-mediator/issues/34)) ([6ec19b1](https://github.com/2060-io/didcomm-mediator/commit/6ec19b1b8c0ad9a83c63ab7364ffb787035611dd))


### Bug Fixes

* Add "v" to version push helm chart to docker hub OCI ([#36](https://github.com/2060-io/didcomm-mediator/issues/36)) ([9395cf3](https://github.com/2060-io/didcomm-mediator/commit/9395cf3fba0ad621214f207dad12dc99bfb03c77))

## [1.2.1](https://github.com/2060-io/didcomm-mediator/compare/v1.2.0...v1.2.1) (2025-07-10)


### Bug Fixes

* Fix image charts template with Chart.Version ([#32](https://github.com/2060-io/didcomm-mediator/issues/32)) ([e5d3d47](https://github.com/2060-io/didcomm-mediator/commit/e5d3d47b5f578b1f2b8ee6697c6fd6a84fc263b0))

## [1.2.0](https://github.com/2060-io/didcomm-mediator/compare/v1.1.0...v1.2.0) (2025-07-09)


### Features

* Upgrade credo-ts-message-pickup-respository-pg v0.0.14 ([#31](https://github.com/2060-io/didcomm-mediator/issues/31)) ([194417b](https://github.com/2060-io/didcomm-mediator/commit/194417b22dadfb890f98ff3d05f16ce3b88898f1))


### Bug Fixes

* Fix image with chart version and remove unnecessary variables ([#28](https://github.com/2060-io/didcomm-mediator/issues/28)) ([167800d](https://github.com/2060-io/didcomm-mediator/commit/167800de5951b9c6867d1383c7b1e97540f14044))
* use exact packaged filename for Helm OCI push ([#30](https://github.com/2060-io/didcomm-mediator/issues/30)) ([91c902a](https://github.com/2060-io/didcomm-mediator/commit/91c902a5006afebe44cabc9f3cc2b87f06685348))

## [1.1.0](https://github.com/2060-io/didcomm-mediator/compare/v1.0.0...v1.1.0) (2025-07-01)


### Features

* add handle max receive bytes messages to MRP client ([#7](https://github.com/2060-io/didcomm-mediator/issues/7)) ([773d2e5](https://github.com/2060-io/didcomm-mediator/commit/773d2e50f2e9d1276ec130277cae92889d827b14))
* Add headers to APNs resolve issue 21 ([#22](https://github.com/2060-io/didcomm-mediator/issues/22)) ([01623a5](https://github.com/2060-io/didcomm-mediator/commit/01623a56784133c7f1c7e23602eb9e5b938715ce))
* add support for configurable persistence postgres methods in Didcomm Mediator ([#10](https://github.com/2060-io/didcomm-mediator/issues/10)) ([024285d](https://github.com/2060-io/didcomm-mediator/commit/024285d736862d3548a9265b7895827312452459))
* Apply new feat to the messages pickup repository client ([#6](https://github.com/2060-io/didcomm-mediator/issues/6)) ([2d098ff](https://github.com/2060-io/didcomm-mediator/commit/2d098ffcbff4df1754b9fb12409f12089fa97fff))
* Implements the setConnectionInfo callback function of the MPR client ([#8](https://github.com/2060-io/didcomm-mediator/issues/8)) ([e43d006](https://github.com/2060-io/didcomm-mediator/commit/e43d0062f045511350ac596c05c77b330285e893))
* Update getConnectionInfo callback to support handle type pushNotification ([#12](https://github.com/2060-io/didcomm-mediator/issues/12)) ([6d85767](https://github.com/2060-io/didcomm-mediator/commit/6d857670807739fb0701c067780f9323f1254c88))
* Update Message Pickup Repository package to version 0.0.12 ([#18](https://github.com/2060-io/didcomm-mediator/issues/18)) ([c4cc510](https://github.com/2060-io/didcomm-mediator/commit/c4cc510565f0d2fad47cbc1c72a2bd6b40a60fa6))
* Update package [@2060](https://github.com/2060).io/credo-ts-message-pickup-repository-pg 0.0.11 ([#17](https://github.com/2060-io/didcomm-mediator/issues/17)) ([bb861e8](https://github.com/2060-io/didcomm-mediator/commit/bb861e8fdf209fccdb5c071495eef663154a563f))
* Upgrade message pickup repository postgres ([#15](https://github.com/2060-io/didcomm-mediator/issues/15)) ([f9e4d3f](https://github.com/2060-io/didcomm-mediator/commit/f9e4d3fc3fcd881d1688a558aef1b3904318e967))
* Upgrade package message-repository-pg 0.0.13 ([#19](https://github.com/2060-io/didcomm-mediator/issues/19)) ([0ea211c](https://github.com/2060-io/didcomm-mediator/commit/0ea211c7a99b2b40b5fdb79b1330526edea1e2b8))
* use Message Pickup Repository client  ([#5](https://github.com/2060-io/didcomm-mediator/issues/5)) ([8ab41af](https://github.com/2060-io/didcomm-mediator/commit/8ab41af78a1286e57bb2c84c039e3058a9d28c66))


### Bug Fixes

* add helm charts ([#20](https://github.com/2060-io/didcomm-mediator/issues/20)) ([8509c97](https://github.com/2060-io/didcomm-mediator/commit/8509c976144893a496565112a76b3e3c04ac29d8))
* Update credo-ts-message-pickup-repository-pg version 0.0.10 ([#16](https://github.com/2060-io/didcomm-mediator/issues/16)) ([900ee00](https://github.com/2060-io/didcomm-mediator/commit/900ee0011a5524847010b42dc66b540238dd04da))
