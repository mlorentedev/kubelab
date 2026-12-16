# Changelog

## [1.14.0](https://github.com/mlorentedev/kubelab/compare/api-v1.13.0...api-v1.14.0) (2026-12-16)


### Features

* **api:** add the forge write worker behind the writes_enabled gate ([#3660](https://github.com/mlorentedev/kubelab/issues/3660)) ([85930fe](https://github.com/mlorentedev/kubelab/commit/85930fe337fdc72e2ca8a14da6b10ac09bcd93f8))
* **api:** add the forge writer adapter for GitHub and Gitea ([#3634](https://github.com/mlorentedev/kubelab/issues/3634)) ([b134827](https://github.com/mlorentedev/kubelab/commit/b1348273c873c7a23457080bdfaad9c780570c37))


### Bug Fixes

* **deps:** bump alpine from 3.24 to 3.25 in /apps/api in the api-docker-minor-patch group ([#3670](https://github.com/mlorentedev/kubelab/issues/3670)) ([a116929](https://github.com/mlorentedev/kubelab/commit/a1169292cdab7c1246007a1560fa56b14e4b173d))

## [1.13.0](https://github.com/mlorentedev/kubelab/compare/api-v1.12.1...api-v1.13.0) (2026-11-17)


### Features

* **api:** add the forge write outbox and audit tables ([#3616](https://github.com/mlorentedev/kubelab/issues/3616)) ([5657e2f](https://github.com/mlorentedev/kubelab/commit/5657e2fce171293a928e38088bdb496ae72416a9))

## [1.12.1](https://github.com/mlorentedev/kubelab/compare/api-v1.12.0...api-v1.12.1) (2026-11-15)


### Bug Fixes

* **api:** serve the console from apps/console only and delete the embedded page ([#3579](https://github.com/mlorentedev/kubelab/issues/3579)) ([9a9d259](https://github.com/mlorentedev/kubelab/commit/9a9d259f7887647d2f9d203929fcef59afafa52e))

## [1.12.0](https://github.com/mlorentedev/kubelab/compare/api-v1.11.0...api-v1.12.0) (2026-11-14)


### Features

* **grafana:** forge statistics from a read-only role on a counts-only view ([#3431](https://github.com/mlorentedev/kubelab/issues/3431)) ([82b3f9d](https://github.com/mlorentedev/kubelab/commit/82b3f9d64ae40b391d451a34b1507bbf97f8fcb7))


### Bug Fixes

* **api:** count a console open on the queue route, which every load of the frontend calls ([#3523](https://github.com/mlorentedev/kubelab/issues/3523)) ([20ff5f8](https://github.com/mlorentedev/kubelab/commit/20ff5f885ddf0719eeca80a3ea218d07f2228d9e))

## [1.11.0](https://github.com/mlorentedev/kubelab/compare/api-v1.10.0...api-v1.11.0) (2026-11-14)


### Features

* **api:** guard the console write routes and accept the machine token on the create only ([#3426](https://github.com/mlorentedev/kubelab/issues/3426)) ([f293060](https://github.com/mlorentedev/kubelab/commit/f293060dd6d8f49ff555c1390188cdd87aa1a7e8))

## [1.10.0](https://github.com/mlorentedev/kubelab/compare/api-v1.9.0...api-v1.10.0) (2026-11-13)


### Features

* **api:** write the forge projection backlog as a structured event ([#3412](https://github.com/mlorentedev/kubelab/issues/3412)) ([e1ac4bc](https://github.com/mlorentedev/kubelab/commit/e1ac4bc5d5982e99625a94bc9a244ae65591d120))

## [1.9.0](https://github.com/mlorentedev/kubelab/compare/api-v1.8.0...api-v1.9.0) (2026-11-12)


### Features

* **api:** write the forge read model's freshness, cycle and webhook failures as JSON events ([#3358](https://github.com/mlorentedev/kubelab/issues/3358)) ([2ed0d10](https://github.com/mlorentedev/kubelab/commit/2ed0d10c6206e80368e312af34206429e73c8702))

## [1.8.0](https://github.com/mlorentedev/kubelab/compare/api-v1.7.2...api-v1.8.0) (2026-11-12)


### Features

* **api:** count the days the operator opens the console ([#3334](https://github.com/mlorentedev/kubelab/issues/3334)) ([0b1bfaf](https://github.com/mlorentedev/kubelab/commit/0b1bfaf21038873f25a26ca6ff05595b5157b1d0))

## [1.7.2](https://github.com/mlorentedev/kubelab/compare/api-v1.7.1...api-v1.7.2) (2026-11-11)


### Bug Fixes

* **api:** retry the forge catalog seed on each reconcile cycle ([#3265](https://github.com/mlorentedev/kubelab/issues/3265)) ([59f1c41](https://github.com/mlorentedev/kubelab/commit/59f1c41f29a771a69ed876a82c31c73dbed64462))

## [1.7.1](https://github.com/mlorentedev/kubelab/compare/api-v1.7.0...api-v1.7.1) (2026-11-11)


### Bug Fixes

* **api:** follow Gitea next links written for its public address ([#3246](https://github.com/mlorentedev/kubelab/issues/3246)) ([ac159e0](https://github.com/mlorentedev/kubelab/commit/ac159e080fa4e195cc71c8d6a9e8e6e8cc3f114f))

## [1.7.0](https://github.com/mlorentedev/kubelab/compare/api-v1.6.0...api-v1.7.0) (2026-11-10)


### Features

* **api:** read an owner's every repository from a forge:owner/* source ([#3238](https://github.com/mlorentedev/kubelab/issues/3238)) ([1064c8b](https://github.com/mlorentedev/kubelab/commit/1064c8b961e35fa384b2a4503b5cbe5f2622c8a8))
* **api:** read every repository of the personal GitHub account in the forge view ([#3239](https://github.com/mlorentedev/kubelab/issues/3239)) ([c2eb6da](https://github.com/mlorentedev/kubelab/commit/c2eb6da12c34487e0fced2b81fbdb1c36afc24f8))
* **api:** read the declared Gitea repositories in the forge view ([#3233](https://github.com/mlorentedev/kubelab/issues/3233)) ([54f1253](https://github.com/mlorentedev/kubelab/commit/54f125396bf3b03bdf84aa0c0132e1b6e1505227))

## [1.6.0](https://github.com/mlorentedev/kubelab/compare/api-v1.5.0...api-v1.6.0) (2026-11-06)


### Features

* **console:** open the page from the console host's root ([#3159](https://github.com/mlorentedev/kubelab/issues/3159)) ([38c9038](https://github.com/mlorentedev/kubelab/commit/38c9038ea88d5c200c24a9ce4c49ce7af3cc23c2))

## [1.5.0](https://github.com/mlorentedev/kubelab/compare/api-v1.4.0...api-v1.5.0) (2026-11-06)


### Features

* **api:** page the console queue with a keyset cursor ([#3116](https://github.com/mlorentedev/kubelab/issues/3116)) ([9a4a029](https://github.com/mlorentedev/kubelab/commit/9a4a0295da6d8a6af44662b0d69f85463bad95bf))

## [1.4.0](https://github.com/mlorentedev/kubelab/compare/api-v1.3.2...api-v1.4.0) (2026-11-06)


### Features

* **console:** serve the forge queue on its own host behind Authelia ([#3107](https://github.com/mlorentedev/kubelab/issues/3107)) ([1b5e724](https://github.com/mlorentedev/kubelab/commit/1b5e7248fd542e5d616a554cf023742be53f4a9d))


### Bug Fixes

* **api:** keep forge deliveries only for the repositories the reconcile reads ([#3068](https://github.com/mlorentedev/kubelab/issues/3068)) ([706fc1f](https://github.com/mlorentedev/kubelab/commit/706fc1fdee2822655e67b83917e230c57947180c))

## [1.3.2](https://github.com/mlorentedev/kubelab/compare/api-v1.3.1...api-v1.3.2) (2026-11-03)


### Bug Fixes

* **api:** retry a failed forge reconcile within a minute ([#3039](https://github.com/mlorentedev/kubelab/issues/3039)) ([9e600b5](https://github.com/mlorentedev/kubelab/commit/9e600b5cc563895e068042612615578a422d69ef))

## [1.3.1](https://github.com/mlorentedev/kubelab/compare/api-v1.3.0...api-v1.3.1) (2026-11-03)


### Bug Fixes

* **api:** move golang.org/x/crypto past the openpgp advisory ([#3041](https://github.com/mlorentedev/kubelab/issues/3041)) ([b4375b9](https://github.com/mlorentedev/kubelab/commit/b4375b95150d16e13fde5948d55afc77b99c7f42))

## [1.3.0](https://github.com/mlorentedev/kubelab/compare/api-v1.2.0...api-v1.3.0) (2026-11-02)


### Features

* **api:** add the forge read model migration ([#2933](https://github.com/mlorentedev/kubelab/issues/2933)) ([f6d9fe8](https://github.com/mlorentedev/kubelab/commit/f6d9fe883a31c9353c9e83120eae6df4bf0c5f62))
* **api:** connect to a Postgres tenant and report it in readiness ([#2932](https://github.com/mlorentedev/kubelab/issues/2932)) ([4917abe](https://github.com/mlorentedev/kubelab/commit/4917abe6fde6dad3cc02f47cb7fe8b302e8702b3))
* **api:** deliver the forge credentials to the API ([#2927](https://github.com/mlorentedev/kubelab/issues/2927)) ([80171ff](https://github.com/mlorentedev/kubelab/commit/80171ff984f236fd22a38be2e2ba5329227ca992))
* **api:** mint GitHub App installation tokens for the forge reader ([#2976](https://github.com/mlorentedev/kubelab/issues/2976)) ([4de3b1a](https://github.com/mlorentedev/kubelab/commit/4de3b1a163b7474feea93149092f007aa43b2247))
* **api:** project stored forge webhooks into the read model ([#3004](https://github.com/mlorentedev/kubelab/issues/3004)) ([75346a3](https://github.com/mlorentedev/kubelab/commit/75346a3036777d2277160d7e41e75f818b7ac32a))
* **api:** read Gitea issues and pull requests behind the forge-neutral reader ([#2658](https://github.com/mlorentedev/kubelab/issues/2658)) ([8655ac2](https://github.com/mlorentedev/kubelab/commit/8655ac2652adeb6c69f74e383bb33f63c722bd29))
* **api:** receive signed forge webhooks into the event store ([#2997](https://github.com/mlorentedev/kubelab/issues/2997)) ([299c094](https://github.com/mlorentedev/kubelab/commit/299c09412c13143faa583287e448746c5cd2e4e7))
* **api:** reconcile the forge read model under an hourly call ceiling ([#3001](https://github.com/mlorentedev/kubelab/issues/3001)) ([58cdce4](https://github.com/mlorentedev/kubelab/commit/58cdce4110f2b23dcfffe549d825f90db009eae8))

## [1.2.0](https://github.com/mlorentedev/kubelab/compare/api-v1.1.6...api-v1.2.0) (2026-10-22)


### Features

* **api:** read GitHub issues and pull requests behind a forge-neutral reader ([#2635](https://github.com/mlorentedev/kubelab/issues/2635)) ([7fb1b01](https://github.com/mlorentedev/kubelab/commit/7fb1b01d7768b23bd405fb8fd62573d75dca4bee))
* **api:** verify forge webhook signatures in constant time ([#2636](https://github.com/mlorentedev/kubelab/issues/2636)) ([a359705](https://github.com/mlorentedev/kubelab/commit/a3597053c5818211c373e6d960747123f7653345))

## [1.1.6](https://github.com/mlorentedev/kubelab/compare/api-v1.1.5...api-v1.1.6) (2026-10-18)


### Bug Fixes

* **api:** bump x/crypto and x/net past the HIGH CVEs the Trivy gate reports ([#2429](https://github.com/mlorentedev/kubelab/issues/2429)) ([7d09373](https://github.com/mlorentedev/kubelab/commit/7d0937312a7a819e1d5c03abed35a3e55db32108))
* **api:** honest liveness and readiness probes ([#2387](https://github.com/mlorentedev/kubelab/issues/2387)) ([ddd3bc4](https://github.com/mlorentedev/kubelab/commit/ddd3bc4c997577804db30269abb46452738115d9))

## [1.1.5](https://github.com/mlorentedev/kubelab/compare/api-v1.1.4...api-v1.1.5) (2026-08-25)


### Bug Fixes

* **api:** bump golang.org/x/text to v0.39.0 for CVE-2026-56852 ([#1382](https://github.com/mlorentedev/kubelab/issues/1382)) ([30f8dc3](https://github.com/mlorentedev/kubelab/commit/30f8dc3f93623a4352a1d44198f78ec1886e2d34))
* **deps:** bump golang from 1.26-alpine to 1.27-alpine in /apps/api in the api-docker-minor-patch group ([#1358](https://github.com/mlorentedev/kubelab/issues/1358)) ([6366074](https://github.com/mlorentedev/kubelab/commit/6366074faa3fe66dc5e87ef7d2c55a3355df0950))
* **images:** say which stage the security gate judges, and patch at build time ([#1388](https://github.com/mlorentedev/kubelab/issues/1388)) ([5325ab6](https://github.com/mlorentedev/kubelab/commit/5325ab6e334334c3cfc9794c8106eed7c2bb76d5))


### Code Refactoring

* **api:** reposition apps/api as the kubelab platform API (ADR-057 D1) ([#1397](https://github.com/mlorentedev/kubelab/issues/1397)) ([3c4de31](https://github.com/mlorentedev/kubelab/commit/3c4de31bc059f4e8e9407a05750223c2a29a1688))

## [1.1.4](https://github.com/mlorentedev/kubelab/compare/api-v1.1.3...api-v1.1.4) (2026-07-08)


### Documentation

* **audit:** 2026-07-06 adversarial codebase audit report ([#840](https://github.com/mlorentedev/kubelab/issues/840)) ([82570dd](https://github.com/mlorentedev/kubelab/commit/82570dda3cd0330a238fa8e407acf1c781fdfc9d))

## [1.1.3](https://github.com/mlorentedev/kubelab/compare/api-v1.1.2...api-v1.1.3) (2026-06-29)


### Bug Fixes

* **k3s:** auto-restart Traefik on Cloudflare token change + toolkit restart command ([#805](https://github.com/mlorentedev/kubelab/issues/805)) ([006f53d](https://github.com/mlorentedev/kubelab/commit/006f53df3a14ec974b9a9f9ad61d18078735cd0d))

## [1.1.2](https://github.com/mlorentedev/kubelab/compare/api-v1.1.1...api-v1.1.2) (2026-06-28)


### Bug Fixes

* **deps:** bump golang from 1.25-alpine to 1.26-alpine in /apps/api in the api-docker-minor-patch group across 1 directory ([#785](https://github.com/mlorentedev/kubelab/issues/785)) ([2b96d67](https://github.com/mlorentedev/kubelab/commit/2b96d67e0434d6db896e9a3fa04a2082efcdeded))

## [1.1.1](https://github.com/mlorentedev/kubelab/compare/api-v1.1.0...api-v1.1.1) (2026-06-26)


### Bug Fixes

* **api:** clear image HIGH/CRITICAL CVEs (alpine 3.24 base + Go deps) ([#769](https://github.com/mlorentedev/kubelab/issues/769)) ([acf4e14](https://github.com/mlorentedev/kubelab/commit/acf4e14e5b04f5847ed800d716c1d0ceaa347bc1))


### Miscellaneous

* **staging:** deploy web sha-72dced2 ([#764](https://github.com/mlorentedev/kubelab/issues/764)) ([e97e257](https://github.com/mlorentedev/kubelab/commit/e97e257c7ecd72cd5c67adc8e758d53e43fdc53e))

## [1.1.0](https://github.com/mlorentedev/kubelab/compare/api-v1.0.0...api-v1.1.0) (2026-05-24)


### Features

* **ssot:** SSOT-012 PR [#3](https://github.com/mlorentedev/kubelab/issues/3) — shared SMTP namespace `infra.smtp.*` (ADR-036) ([#210](https://github.com/mlorentedev/kubelab/issues/210)) ([094af52](https://github.com/mlorentedev/kubelab/commit/094af5215e560794f09b2224036c080159070bf9))

## 1.0.0 (2026-03-16)


### Features

* **infra:** ADR-020 Phase 3, errors service, SSOT audit, trunk-based CI, release-please ([a55de2c](https://github.com/mlorentedev/kubelab/commit/a55de2c3ee2c01d75f94aa54d2e1056d088c3966))
* **infra:** Helm H1 — umbrella chart, unified deploy, CI hardening ([#93](https://github.com/mlorentedev/kubelab/issues/93)) ([8f5199d](https://github.com/mlorentedev/kubelab/commit/8f5199d9831f329b4ef8264b35a47812713e72b2))
* **infra:** Helm H1, CI release-please, test cleanup ([#94](https://github.com/mlorentedev/kubelab/issues/94)) ([8ae43d0](https://github.com/mlorentedev/kubelab/commit/8ae43d0bc44aed18ab68c7513008d3eeb95160a5))

## Changelog
