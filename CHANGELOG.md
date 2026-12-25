# Changelog

## [0.3.0](https://github.com/Aetf/proflame/compare/v0.2.1...v0.3.0) (2026-12-25)


### Features

* tell the handset's modes apart, and whether the fire is lit ([#23](https://github.com/Aetf/proflame/issues/23)) ([7fde8a5](https://github.com/Aetf/proflame/commit/7fde8a5cee4b5b129c951496bdeffdf4ae4f5312))

## [0.2.1](https://github.com/Aetf/proflame/compare/v0.2.0...v0.2.1) (2026-12-12)


### Bug Fixes

* match transmit timing to the original remotes ([#20](https://github.com/Aetf/proflame/issues/20)) ([efef3de](https://github.com/Aetf/proflame/commit/efef3dec2b1266b2d7da80632b5186ee4c4fe6a7))
* send five frames per command, as the remote does ([efef3de](https://github.com/Aetf/proflame/commit/efef3dec2b1266b2d7da80632b5186ee4c4fe6a7))

## [0.2.0](https://github.com/Aetf/proflame/compare/v0.1.1...v0.2.0) (2026-12-05)


### Features

* decode every frame in a burst that holds several ([3690935](https://github.com/Aetf/proflame/commit/36909358def94126b99f6aa76f3fdda043d9f977))

## [0.1.1](https://github.com/Aetf/proflame/compare/v0.1.0...v0.1.1) (2026-09-12)


### Bug Fixes

* decode frames that end on a trailing space ([500a560](https://github.com/Aetf/proflame/commit/500a560b099d38a3af44f7ce06bb99cb744fab0f))

## 0.1.0 (2026-08-20)


### Features

* extract the protocol into a standalone, transceiver-agnostic library ([b509308](https://github.com/Aetf/proflame/commit/b509308b39bd1f887d23f14a9ecacbc9c02561cc))


### Documentation

* add a README as the entry point, drop committed bytecode ([0d250e6](https://github.com/Aetf/proflame/commit/0d250e66dcae1ab94053844aade79efbe6806b32))
* cmd.csv's true provenance, and the last of the process narrative ([72ac0bf](https://github.com/Aetf/proflame/commit/72ac0bff508ad7d71a579a3ac40cc6a1e25c2c50))
* decode the Proflame frame format from our own captures ([537ddb2](https://github.com/Aetf/proflame/commit/537ddb2d98b4ec0ce2a33bf1bd0a38c67a5ff5f9))
* M1 closed — a replayed frame ignited the fireplace ([df370cd](https://github.com/Aetf/proflame/commit/df370cdf46633db62ede48d34f9b90fbb0f0d274))
* publication pass — README, acknowledgments, and CI via uv sync ([edac434](https://github.com/Aetf/proflame/commit/edac4342d0735bb87052ba58e75f9c41d4a1eef2))
* related work — smartfire, rtl_433's decoder, and HACS-Proflame2 ([6d1aab3](https://github.com/Aetf/proflame/commit/6d1aab38649875d554be9e1d813d0ff50e7e08b4))
* solve the Proflame checksum from the inherited packet table ([4a3102f](https://github.com/Aetf/proflame/commit/4a3102f6b38ab5172c199517e2a98863e1fefeff))
