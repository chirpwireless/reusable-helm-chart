Versions after 1.19.0 are described in the GitHub releases of this repository only.

# [1.19.0](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.18.0...v1.19.0) (2026-11-30)


### Features

* **deployment:** optional terminationGracePeriodSeconds ([51379c7](https://github.com/chirpwireless/reusable-helm-chart/commit/51379c7b6693ba9fe79bae23e8606fb0a1ebaf51))

# [1.18.0](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.17.1...v1.18.0) (2026-11-26)


### Bug Fixes

* **networkpolicy:** drop the podSelector override, require NAT64 exceptions under ::/0 ([e8f29be](https://github.com/chirpwireless/reusable-helm-chart/commit/e8f29be5d2d9d1c3c1543e89b5d9b1e707f20851))
* **networkpolicy:** one address family per egress destination, no IPv4-mapped destinations ([7b89a20](https://github.com/chirpwireless/reusable-helm-chart/commit/7b89a206d003b2c6dd30ab5ef0f63a8cbfed5a07))
* **networkpolicy:** refuse egress destinations that open internal addresses ([6cb6310](https://github.com/chirpwireless/reusable-helm-chart/commit/6cb6310c7912783df0f54312cf60693c75f092ce))
* **networkpolicy:** validate 0.0.0.0/0 except on Helm 3, treat null restrictIngress as default ([df22489](https://github.com/chirpwireless/reusable-helm-chart/commit/df22489dd6cadb92ee822c3ba4b453b532d844ed))


### Features

* **networkpolicy:** add egress rules, restrictIngress and podSelector ([0c6ede6](https://github.com/chirpwireless/reusable-helm-chart/commit/0c6ede698166a46a4b96c379046e9a2b43cae188))

## [1.17.1](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.17.0...v1.17.1) (2026-11-14)


### Bug Fixes

* **affinity:** select the release's own pods so replicas spread across nodes ([5aab04a](https://github.com/chirpwireless/reusable-helm-chart/commit/5aab04adde74101495c255d5e08a0ec20786428b))

# [1.17.0](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.16.0...v1.17.0) (2026-10-05)


### Bug Fixes

* cover the enabled NetworkPolicy render path in CI and packaging ([7963822](https://github.com/chirpwireless/reusable-helm-chart/commit/79638223da6e1d774318cf7dac866bd6946dd7ae))
* harden NetworkPolicy schema and assert rendered policy shape in CI ([e681445](https://github.com/chirpwireless/reusable-helm-chart/commit/e681445fd6779c83b4e0b3b6ad70014916f513a9))
* **networkpolicy:** close the remaining accidental allow-all shapes in the schema ([9c37d7d](https://github.com/chirpwireless/reusable-helm-chart/commit/9c37d7db5ee5c0757b9df29bfc6ba50f039c2610))
* **networkpolicy:** reject misspelled or allow-all values and assert the rendered rules ([1f1e29e](https://github.com/chirpwireless/reusable-helm-chart/commit/1f1e29e42888b95f266c807b988d7c003ac25fc9))


### Features

* add optional NetworkPolicy template ([1a7b331](https://github.com/chirpwireless/reusable-helm-chart/commit/1a7b33102dde455cb70e9947be3f84b817c87368))

# [1.16.0](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.15.1...v1.16.0) (2026-04-20)


### Features

* Rename AGNETS.md to CLAUDE.md ([f88072f](https://github.com/chirpwireless/reusable-helm-chart/commit/f88072f5316f99f22cd543328f8e66d647e45df7))
* Set default ttl for external-secrets 1 hour ([c7a6c76](https://github.com/chirpwireless/reusable-helm-chart/commit/c7a6c76351bb52b7ba5acdf53fc2e59bf9f8dd91))

## [1.15.1](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.15.0...v1.15.1) (2026-03-20)


### Bug Fixes

* Add OIDC authentication, gRPC method type configuration, and rate limiting for gRPC routes ([5603ff2](https://github.com/chirpwireless/reusable-helm-chart/commit/5603ff293c26a545ae713399c54f04709e4102b0))

# [1.15.0](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.14.0...v1.15.0) (2026-03-13)


### Features

* Reorganize Gateway API templates and add GRPCRoute, TLSRoute, CORS, and traffic management support ([f03ff72](https://github.com/chirpwireless/reusable-helm-chart/commit/f03ff72ff660bdd160de999eaf57966696ba2170))

# [1.14.0](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.13.0...v1.14.0) (2026-03-04)


### Bug Fixes

* Simplify NATS JetStream template logic and quote description fields ([d84b240](https://github.com/chirpwireless/reusable-helm-chart/commit/d84b2408771f559a823c597be6d54d3aea5d0e55))


### Features

* Add optional name field for NATS JetStream Streams and Consumers ([3bef538](https://github.com/chirpwireless/reusable-helm-chart/commit/3bef538cfbf443ee1cf25aaa336280dd9bdca8ce))

# [1.13.0](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.12.1...v1.13.0) (2026-02-27)


### Features

* Add NATS JetStream Stream and Consumer support ([abf1bc7](https://github.com/chirpwireless/reusable-helm-chart/commit/abf1bc731263d9649b6baf972f3c17a4df80922c))

## [1.12.1](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.12.0...v1.12.1) (2026-02-16)


### Bug Fixes

* Change rate limiting from Global to Local in BackendTrafficPolicy ([65d799f](https://github.com/chirpwireless/reusable-helm-chart/commit/65d799fa4c2fa1316239f3ec8cac2313ea9c62ae))

# [1.12.0](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.11.0...v1.12.0) (2026-02-13)


### Features

* Add Gateway API support with HTTPRoute, rate limiting, and authentication ([48932b1](https://github.com/chirpwireless/reusable-helm-chart/commit/48932b18194b03a2f8b8c07d668955f83dbe1249))

# [1.11.0](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.10.4...v1.11.0) (2026-01-06)


### Features

* Switch external-secrets.io api version to v1 ([88a0aa7](https://github.com/chirpwireless/reusable-helm-chart/commit/88a0aa72c32d99024f96a61294ec5a9513a73f2e))

## [1.10.4](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.10.3...v1.10.4) (2025-11-28)


### Bug Fixes

* Add resources for init containers ([77b007b](https://github.com/chirpwireless/reusable-helm-chart/commit/77b007b78d86d170d47aab873ef7eadf2e1104b9))

## [1.10.3](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.10.2...v1.10.3) (2025-11-28)


### Bug Fixes

* Add PVC annotations ([f0a1256](https://github.com/chirpwireless/reusable-helm-chart/commit/f0a1256ec55a0d90969a7eb94e8e032f5c539664))
* Mount init container config maps ([c39edd7](https://github.com/chirpwireless/reusable-helm-chart/commit/c39edd79b728f5c9ef134dc5cd92288d00751df3))
* Small fixes ([955a928](https://github.com/chirpwireless/reusable-helm-chart/commit/955a92897ed83d02d1d0e3d8225544da38bdfd1f))

## [1.10.2](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.10.1...v1.10.2) (2025-11-28)


### Bug Fixes

* Small fixes ([3aae68f](https://github.com/chirpwireless/reusable-helm-chart/commit/3aae68f59d60a57cc86f28a5582568c4faaf0ecd))

## [1.10.1](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.10.0...v1.10.1) (2025-10-21)


### Bug Fixes

* use correct scope reference for configMap name in cronjob template ([6f15b00](https://github.com/chirpwireless/reusable-helm-chart/commit/6f15b00425d30bdda15fa509225048860e8b2770))

# [1.10.0](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.9.0...v1.10.0) (2025-10-20)


### Bug Fixes

* correct indentation level for resources block in cronjob template from 14 to 16 spaces ([01291bf](https://github.com/chirpwireless/reusable-helm-chart/commit/01291bfa280e0ac2154f6fd534fb9b5b430aba46))


### Features

* add resource limits and file mount support to cronjob template ([876e9d7](https://github.com/chirpwireless/reusable-helm-chart/commit/876e9d78c61583b4ffaa290a39c6330615e73c3d))

# [1.9.0](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.8.1...v1.9.0) (2025-10-06)


### Features

* add support for external and extra secrets in Helm chart ([aa6660e](https://github.com/chirpwireless/reusable-helm-chart/commit/aa6660edbc19e4f7ffd30d99e9f2f5949d26cfdf))

## [1.8.1](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.8.0...v1.8.1) (2025-10-01)


### Bug Fixes

* add MongoDB configuration schema and move values section ([f03f569](https://github.com/chirpwireless/reusable-helm-chart/commit/f03f569f7371e978efc4bc862b439de3d4e55b1f))
* correct path to extraMemoryMount values in deployment template ([288056d](https://github.com/chirpwireless/reusable-helm-chart/commit/288056d93f580bc409d7110630745fda48336ea1))

# [1.8.0](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.7.0...v1.8.0) (2025-09-29)


### Features

* add MongoDB configuration options to Helm chart values ([28c8848](https://github.com/chirpwireless/reusable-helm-chart/commit/28c8848045645ba62629d326cb178ec40a781fb5))

# [1.7.0](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.6.0...v1.7.0) (2025-09-25)


### Features

* add extraFileMount support for mounting config files in helm chart ([dd9bc9c](https://github.com/chirpwireless/reusable-helm-chart/commit/dd9bc9c1b9c3e0753cb624b659c3add53f06147d))

# [1.6.0](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.5.3...v1.6.0) (2025-09-24)


### Features

* add args parameter to Helm chart for container command arguments ([6c699ac](https://github.com/chirpwireless/reusable-helm-chart/commit/6c699acc14a2bc027966c99337933363eb044c6c))
* add kyverno.io/watch-secret label for deployments ([47c1a78](https://github.com/chirpwireless/reusable-helm-chart/commit/47c1a78f24e8183cb9810b28c91ffe1346e75bca))

## [1.5.3](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.5.2...v1.5.3) (2025-07-14)


### Bug Fixes

* Update cronjob extra env variables ([cd5b5b4](https://github.com/chirpwireless/reusable-helm-chart/commit/cd5b5b40eb466259e599329c70de2f0c0f2b083a))

## [1.5.2](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.5.1...v1.5.2) (2025-07-14)


### Bug Fixes

* Update cronjob deployment ([26a12cf](https://github.com/chirpwireless/reusable-helm-chart/commit/26a12cf277741a434bed6e653513d92ff3e2c30c))

## [1.5.1](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.5.0...v1.5.1) (2025-06-26)


### Bug Fixes

* add dynamic volume binding to PVC template using lookup function ([35aece6](https://github.com/chirpwireless/reusable-helm-chart/commit/35aece67d604b2dc95b18fa39ce6052dca119b27))

# [1.5.0](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.4.5...v1.5.0) (2025-06-26)


### Features

* add keep annotation to PVC and remove volumeName field from schema ([1fffac2](https://github.com/chirpwireless/reusable-helm-chart/commit/1fffac280677ad4d07e60935430c93e08629ca37))

## [1.4.5](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.4.4...v1.4.5) (2025-06-26)


### Bug Fixes

* remove volumeName option from persistence configuration in Helm chart ([4f34c7d](https://github.com/chirpwireless/reusable-helm-chart/commit/4f34c7d643481f538a611de6d5ddad4849cf9c48))

## [1.4.4](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.4.3...v1.4.4) (2025-06-24)


### Bug Fixes

* add external secrets support for database migrations ([7573ccc](https://github.com/chirpwireless/reusable-helm-chart/commit/7573ccc9843cc193c219c428b994c4f0e24d6cca))

## [1.4.3](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.4.2...v1.4.3) (2025-06-19)


### Bug Fixes

* add proper indentation to command blocks in Helm templates ([0554ee4](https://github.com/chirpwireless/reusable-helm-chart/commit/0554ee46d6b2595ab9f19ddca13ef4227993b550))

## [1.4.2](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.4.1...v1.4.2) (2025-06-19)


### Bug Fixes

* update command field defaults from empty string array to empty array ([748ce9d](https://github.com/chirpwireless/reusable-helm-chart/commit/748ce9df0aa28e60edfddb388aeaff0116ea7548))
* update command fields to use array type instead of string in Helm chart ([570d4c1](https://github.com/chirpwireless/reusable-helm-chart/commit/570d4c148d859316208219e78b9a7ffb45242d23))

## [1.4.1](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.4.0...v1.4.1) (2025-06-19)


### Bug Fixes

* add securityContext support for application containers in helm chart ([4478c3f](https://github.com/chirpwireless/reusable-helm-chart/commit/4478c3fe2fc05144f838f2157fe6428650c4fc90))
* simplify PVC template by removing labels and updating name suffix ([94db447](https://github.com/chirpwireless/reusable-helm-chart/commit/94db4477b1142c49e7f8ba357e434b421b985306))

# [1.4.0](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.3.3...v1.4.0) (2025-06-19)


### Features

* add persistent volume claim support to helm chart ([d25fbf3](https://github.com/chirpwireless/reusable-helm-chart/commit/d25fbf33ae6adda5a37723438af879c8a3b2e975))

## [1.3.3](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.3.2...v1.3.3) (2025-06-16)


### Bug Fixes

* remove duplicate extraEnv loop and add resources configuration in container helper template ([bb79556](https://github.com/chirpwireless/reusable-helm-chart/commit/bb79556907333ea25be46effbe536c853172c0e7))

## [1.3.2](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.3.1...v1.3.2) (2025-06-16)


### Bug Fixes

* make value field optional in environment variables schema ([e593247](https://github.com/chirpwireless/reusable-helm-chart/commit/e593247682c6c6556070f1fb2e96f01fc9fb7b2e))
* move sidecar containers after main application container in deployment template ([b00e5f3](https://github.com/chirpwireless/reusable-helm-chart/commit/b00e5f33a2188a1f075815199d86a46f21f8cd06))

## [1.3.1](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.3.0...v1.3.1) (2025-06-16)


### Bug Fixes

* update git clone URL to use full repository path in helm chart release workflow ([40e51c8](https://github.com/chirpwireless/reusable-helm-chart/commit/40e51c855ea8c2de54e2fbf01c17f69e854641b4))
* update validation for schema ([300ab31](https://github.com/chirpwireless/reusable-helm-chart/commit/300ab31e81d7b28b963898ec34f1021f1bb5365c))

# [1.3.0](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.2.1...v1.3.0) (2025-06-16)


### Bug Fixes

* simplify environment variable handling in helm templates ([f1e85be](https://github.com/chirpwireless/reusable-helm-chart/commit/f1e85be75d3e476147cbcce0909219dbe5bf69de))


### Features

* add Liquibase database migration job with configurable settings ([0381dab](https://github.com/chirpwireless/reusable-helm-chart/commit/0381dab010ab45fd5d536cade7c978df2dadb27f))

## [1.2.1](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.2.0...v1.2.1) (2025-06-16)


### Bug Fixes

* correct variable scope in extraVolumeMounts range loop ([48e6fed](https://github.com/chirpwireless/reusable-helm-chart/commit/48e6fedb5a329131898617a508532f6fe70a44da))

# [1.2.0](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.1.0...v1.2.0) (2025-06-16)


### Bug Fixes

* update ingress and service port handling in NOTES.txt ([d50ef5b](https://github.com/chirpwireless/reusable-helm-chart/commit/d50ef5bdf334b2583f717b61caa6ef8dbfa667f6))


### Features

* add service port configuration and extra volume mounts to helm chart templates ([df95be3](https://github.com/chirpwireless/reusable-helm-chart/commit/df95be3e8abba79caa5a03a7318e8f0aac0bd8f4))
* convert ingress from single object to array to support multiple ingress definitions ([90322ae](https://github.com/chirpwireless/reusable-helm-chart/commit/90322ae69da4b41c825bad301121f8460b07c6c3))

# [1.1.0](https://github.com/chirpwireless/reusable-helm-chart/compare/v1.0.0...v1.1.0) (2025-06-13)


### Features

* add cluster-level RBAC templates for non-namespaced deployments ([9e5ed4c](https://github.com/chirpwireless/reusable-helm-chart/commit/9e5ed4c974385b039fd4dbacd28ab2115a7a3c33))
* add cronjob support and fix volume mount indentation in deployment template ([de8e9bd](https://github.com/chirpwireless/reusable-helm-chart/commit/de8e9bd88d3ee8c98a2e3cabb5800ddc7de4d217))
* add support for custom volume mounts in helm chart deployment ([9d66777](https://github.com/chirpwireless/reusable-helm-chart/commit/9d6677716bc4426ee81acde04bb422083388090a))

# 1.0.0 (2025-06-13)


### Bug Fixes

* add automount option for service account token in Helm chart schema ([2c13b3a](https://github.com/chirpwireless/reusable-helm-chart/commit/2c13b3a42d37591fa8b244857c2cea941556916f))
* correct charts directory path in helm chart release workflow ([5d67102](https://github.com/chirpwireless/reusable-helm-chart/commit/5d6710212fc38e5c64754772d1623c324cb00cf8))
* Small bugfixes to test release flow ([bc3d8c2](https://github.com/chirpwireless/reusable-helm-chart/commit/bc3d8c217d8622a68a28eaae3c2019fc89a63afd))
* update git remote handling to use separate authenticated origin for pushes ([f3effeb](https://github.com/chirpwireless/reusable-helm-chart/commit/f3effeb65f9b668f670b97141e297e42b676b226))
* update GitHub token reference to use default GITHUB_TOKEN ([b30b810](https://github.com/chirpwireless/reusable-helm-chart/commit/b30b810d352ed17a0964ec1c3efe3f3cc21b3120))
* update GitHub token to use GH_CI_PASSWORD secret for semantic release ([7214e61](https://github.com/chirpwireless/reusable-helm-chart/commit/7214e6142a8488285f8b2377996867e47c38c607))
* update helm chart paths from . to chart in validation workflow ([1839506](https://github.com/chirpwireless/reusable-helm-chart/commit/183950685b3e15515bbcd58a83bfd2126a217531))
* update helm chart paths from root to charts directory in CI workflow ([88ab3cb](https://github.com/chirpwireless/reusable-helm-chart/commit/88ab3cb54716308e7f29a60a07d44924e433b51a))
* update helm repository URLs to use reusable-helm-chart path ([64ab821](https://github.com/chirpwireless/reusable-helm-chart/commit/64ab821d8f1cbd41369f528f1e836f4d817bdec6))
* update semantic-release condition check to use string comparison ([7355dc4](https://github.com/chirpwireless/reusable-helm-chart/commit/7355dc4623b2db123f88c9d547dd4a8ee896338e))
* update serviceAccount template ([107a07a](https://github.com/chirpwireless/reusable-helm-chart/commit/107a07a524585ed31307e00c5bc0a3d00e746f10))


### Features

* add chart-releaser config file and integrate with release workflow ([b816089](https://github.com/chirpwireless/reusable-helm-chart/commit/b816089f4d109ffe58950ede70090e382299011e))
* add maintainer list ([ddb2fd5](https://github.com/chirpwireless/reusable-helm-chart/commit/ddb2fd5dd229b4288732559b4e3dd3936ac3e6fa))
* add support for sidecar containers in helm chart with configurable mounts and env vars ([70870f9](https://github.com/chirpwireless/reusable-helm-chart/commit/70870f97eb475cba0ced13b1f8eae5fc58f80979))
* enable service account creation by default ([12ee542](https://github.com/chirpwireless/reusable-helm-chart/commit/12ee5424dfd867a111b8801033ededad700e6673))
* remove scheduled label ([1347083](https://github.com/chirpwireless/reusable-helm-chart/commit/1347083a1dd689444f00006986654909e40554e1))
* trigger github-action ([18a2dd5](https://github.com/chirpwireless/reusable-helm-chart/commit/18a2dd5d55d34aa8d0a3f5827b33d62e6985dbfb))
