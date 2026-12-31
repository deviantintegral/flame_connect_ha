# Changelog

## [0.3.4](https://github.com/deviantintegral/flame_connect_ha/compare/v0.3.3...v0.3.4) (2026-12-31)


### Bug Fixes

* stop using APIs deprecated in Home Assistant 2026.11 and 2026.12 ([#241](https://github.com/deviantintegral/flame_connect_ha/issues/241)) ([@bob-laz](https://github.com/bob-laz)) ([fb05285](https://github.com/deviantintegral/flame_connect_ha/commit/fb05285eb0f0993312c5b1b5dc361fe841e2524e))

## [0.3.3](https://github.com/deviantintegral/flame_connect_ha/compare/v0.3.2...v0.3.3) (2026-09-11)


### Bug Fixes

* do not treat a cancelled caller as a failed refresh ([d2913f4](https://github.com/deviantintegral/flame_connect_ha/commit/d2913f41c488f5d86b0475d8cb323cdf1a8afa84))

## [0.3.2](https://github.com/deviantintegral/flame_connect_ha/compare/v0.3.1...v0.3.2) (2026-09-09)


### Bug Fixes

* recover from a failed coordinator refresh instead of wedging ([#159](https://github.com/deviantintegral/flame_connect_ha/issues/159)) ([b164fc9](https://github.com/deviantintegral/flame_connect_ha/commit/b164fc97ee34786ae87dad7f848dbc64290e0c5d))

## [0.3.1](https://github.com/deviantintegral/flame_connect_ha/compare/v0.3.0...v0.3.1) (2026-09-09)


### Bug Fixes

* **deps:** preserve heat settings when turning on the fireplace ([#158](https://github.com/deviantintegral/flame_connect_ha/issues/158)) ([5449694](https://github.com/deviantintegral/flame_connect_ha/commit/5449694445e195c6895896f7cd741fc3e648bf7a))


### Documentation

* mark as default in HACS ([9e6da98](https://github.com/deviantintegral/flame_connect_ha/commit/9e6da988dccae1b5c8755e8b24a0dd0297396522))
* mark brands as implemented ([d4d552f](https://github.com/deviantintegral/flame_connect_ha/commit/d4d552f2ec3859c759ac9a7fef57c757dfcd799d))

## [0.3.0](https://github.com/deviantintegral/flame_connect_ha/compare/v0.2.3...v0.3.0) (2026-07-03)


### Features

* **release-please:** include commit authors in release notes ([9b97691](https://github.com/deviantintegral/flame_connect_ha/commit/9b97691952242d1830b790f7f5512f6ab4e27a7c))


### Bug Fixes

* **climate:** keep setpoint in Celsius regardless of device display unit ([43c2b99](https://github.com/deviantintegral/flame_connect_ha/commit/43c2b99d3c67a075d6f4292c0591d52edb81e659))
* **release-please:** move config to root level ([fa838fc](https://github.com/deviantintegral/flame_connect_ha/commit/fa838fcc88fa577d3a9cab5ccb2c4095c9a1a368))

## [0.2.3](https://github.com/deviantintegral/flame_connect_ha/compare/v0.2.2...v0.2.3) (2026-06-26)


### Bug Fixes

* **docs:** stale links for docs and issues ([#105](https://github.com/deviantintegral/flame_connect_ha/issues/105)) ([a751082](https://github.com/deviantintegral/flame_connect_ha/commit/a75108276918e7cede5934ac87ab951b07df9f4d))

## [0.2.2](https://github.com/deviantintegral/flame_connect_ha/compare/v0.2.1...v0.2.2) (2026-03-21)


### Bug Fixes

* abort setup when no WiFi-connected fireplaces found ([#60](https://github.com/deviantintegral/flame_connect_ha/issues/60)) ([89586db](https://github.com/deviantintegral/flame_connect_ha/commit/89586db8eef0bc4d2996f1c1b4205f076d5d6a64))

## [0.2.1](https://github.com/deviantintegral/flame_connect_ha/compare/v0.2.0...v0.2.1) (2026-03-11)


### Bug Fixes

* handle None fires and empty overviews from API ([#55](https://github.com/deviantintegral/flame_connect_ha/issues/55)) ([#56](https://github.com/deviantintegral/flame_connect_ha/issues/56)) ([1fdcaa6](https://github.com/deviantintegral/flame_connect_ha/commit/1fdcaa6b7665b95c2655326852c52556f9d7fe17))
* rename "FlameConnect" to "Flame Connect" in all user-facing text ([#49](https://github.com/deviantintegral/flame_connect_ha/issues/49)) ([7805622](https://github.com/deviantintegral/flame_connect_ha/commit/780562216c885e44a21798bdd7abbf86a56f6416))

## [0.2.0](https://github.com/deviantintegral/flame_connect_ha/compare/v0.1.1...v0.2.0) (2026-03-07)


### Features

* add Dimplex brand support ([#39](https://github.com/deviantintegral/flame_connect_ha/issues/39)) ([938c492](https://github.com/deviantintegral/flame_connect_ha/commit/938c4920a9dc151138ad5c3e1deb7e90f36d3ac6))


### Bug Fixes

* update CI venv cache keys and add Renovate tracking for Python version ([#45](https://github.com/deviantintegral/flame_connect_ha/issues/45)) ([74f6758](https://github.com/deviantintegral/flame_connect_ha/commit/74f6758c9e72e91fe1d52213504437604120138d))


### Documentation

* show how to log flameconnect ([e5afcd2](https://github.com/deviantintegral/flame_connect_ha/commit/e5afcd26d557f118ac2187333d1c0c011321758b))

## [0.1.1](https://github.com/deviantintegral/flame_connect_ha/compare/v0.1.0...v0.1.1) (2026-03-03)


### Bug Fixes

* **coordinator:** add optimistic state updates to write methods ([#26](https://github.com/deviantintegral/flame_connect_ha/issues/26)) ([aeca209](https://github.com/deviantintegral/flame_connect_ha/commit/aeca20945f9854fca1f21f155b138cfd9ca74bfb))
* use fire discovery data for device info instead of overview ([#32](https://github.com/deviantintegral/flame_connect_ha/issues/32)) ([4c71605](https://github.com/deviantintegral/flame_connect_ha/commit/4c716050994d53790e3c6446cbae95b7e01e6f9c))


### Documentation

* add initial quality scale eval ([3424656](https://github.com/deviantintegral/flame_connect_ha/commit/34246561a5236f42f5c0b239591d9282063a2f2e))
* fix links and badges for flame_connect_ha ([#30](https://github.com/deviantintegral/flame_connect_ha/issues/30)) ([cf5298e](https://github.com/deviantintegral/flame_connect_ha/commit/cf5298ed8e1f3918ce0a4f077fd4c2ba7f515d36))
* replace docker desktop with better solutions ([8aa1bb2](https://github.com/deviantintegral/flame_connect_ha/commit/8aa1bb2f39b8f7d6fd5702d999d55d8e2e5b3e78))
* set HACS badge to custom ([#31](https://github.com/deviantintegral/flame_connect_ha/issues/31)) ([4fab09b](https://github.com/deviantintegral/flame_connect_ha/commit/4fab09b7c2605f2c4926247bba57d15fbb8f84bb))

## 0.1.0 (2026-02-28)


### Features

* add AI task manager configuration and infrastructure ([dd5df81](https://github.com/deviantintegral/flame_connect_ha/commit/dd5df81c11240f0d2f3b50d5e0d3b2500d5941b3))
* add boost duration number entity and boost end sensor ([3e5e596](https://github.com/deviantintegral/flame_connect_ha/commit/3e5e596c25a6741727026eb206bb8113a08624a5))
* add coordinator, integration entry, repairs, and diagnostics ([b19f20a](https://github.com/deviantintegral/flame_connect_ha/commit/b19f20ac8c74955674d6bb6ac96b6e8babd74584))
* add FlameConnect HA integration plan ([ca1625d](https://github.com/deviantintegral/flame_connect_ha/commit/ca1625d8b784bc9e82fcef78313e390c25206a20))
* add MSAL token management module for FlameConnect auth ([6dee09a](https://github.com/deviantintegral/flame_connect_ha/commit/6dee09aca021d89d6ff19f59778e5fc97279ba1e))
* add release-please for automated releases ([#16](https://github.com/deviantintegral/flame_connect_ha/issues/16)) ([80055a7](https://github.com/deviantintegral/flame_connect_ha/commit/80055a71decf51ad43c667fb9d027c2a232ae253))
* add specific MDI icons to all entity descriptions ([88bbe3c](https://github.com/deviantintegral/flame_connect_ha/commit/88bbe3cb809aafac93bd615e367876b12c8b19db))
* add timer end timestamp sensor ([b3ffb28](https://github.com/deviantintegral/flame_connect_ha/commit/b3ffb28bde0c0f7615a9b8ab330c0996f2b46ec4))
* enable debug logging from flameconnect library ([992964d](https://github.com/deviantintegral/flame_connect_ha/commit/992964d3fd85b373ddbcddbe8737f40ad6be4e90))
* gate entity creation on FireFeatures flags ([eee476d](https://github.com/deviantintegral/flame_connect_ha/commit/eee476d0a107c104c3a250019333857c82cd9b21))
* implement all 7 entity platforms ([86a7a7c](https://github.com/deviantintegral/flame_connect_ha/commit/86a7a7ce698d0ba11c2dc1e3552f2b904bf7436b))
* initialize integration as FlameConnect with domain flameconnect ([bfacb5e](https://github.com/deviantintegral/flame_connect_ha/commit/bfacb5e30b2c5dbf95b17110933ff9fcc942d674))
* remove scaffold code and set up project infrastructure ([1d043af](https://github.com/deviantintegral/flame_connect_ha/commit/1d043af4b93c9b1ab440cc55e5690863960d6829))
* rewrite base entity for multi-device fireplace support ([2ce80cb](https://github.com/deviantintegral/flame_connect_ha/commit/2ce80cb85a573ca4153ff3246f735c7e1e70c051))
* rewrite config flow for Azure AD B2C authentication ([2f997ad](https://github.com/deviantintegral/flame_connect_ha/commit/2f997ad9651c001bdd0636b62c01d174cb95377c))
* rewrite translations for FlameConnect entities and config flow ([09f887d](https://github.com/deviantintegral/flame_connect_ha/commit/09f887ddae1a5a202e60ff632c4b6ff16eb48e1c))
* schedule coordinator refresh 60s after timer expiry ([99fcb0a](https://github.com/deviantintegral/flame_connect_ha/commit/99fcb0a84f163f7ffda0be7cf435bcb4829930ed))
* upgrade flameconnect to 0.4.0 and log feature flags ([60ed3e6](https://github.com/deviantintegral/flame_connect_ha/commit/60ed3e6fb09063ab8c558e70d75a9a32cdb2290d))
* write timer duration to API immediately when timer is running ([33cbb4c](https://github.com/deviantintegral/flame_connect_ha/commit/33cbb4cdd05f8d47014d9d6a371c2f8653243e64))


### Bug Fixes

* absorb pending debounced writes into immediate writes ([593ac79](https://github.com/deviantintegral/flame_connect_ha/commit/593ac79cec61958509e7a036fac1a9c8194ac13b))
* async coroutine return in setup ([7cfb3bc](https://github.com/deviantintegral/flame_connect_ha/commit/7cfb3bc65416df4a83d3bc14c1e61bd67431b2aa))
* defer timer/boost end sensor init until hass is available ([4e602db](https://github.com/deviantintegral/flame_connect_ha/commit/4e602db58cdd7b3d870e6cc8887f4db564d72f9b))
* pythonpaths for imports ([37abdc1](https://github.com/deviantintegral/flame_connect_ha/commit/37abdc1507af7da7d638d0ef091689d00d36b98a))
* replace remaining jpawlowski references in README.md ([59cb7b6](https://github.com/deviantintegral/flame_connect_ha/commit/59cb7b66238d91806a039d69c782eb76f8866408))
* resolve hassfest CI validation errors ([#7](https://github.com/deviantintegral/flame_connect_ha/issues/7)) ([adfa26f](https://github.com/deviantintegral/flame_connect_ha/commit/adfa26f3f8571e92f39533089112cd9f2534d8bc))
* resolve ruff import sorting errors in handler.py and base.py ([017bcf8](https://github.com/deviantintegral/flame_connect_ha/commit/017bcf85d5c89ac0de43f7130d14b852bc2d4409))
* revert default_name and detect heat from overview parameters ([0231a8e](https://github.com/deviantintegral/flame_connect_ha/commit/0231a8e410b8452f278783c19859547c1a340855))
* show timer end sensor as unavailable when timer is off ([32a2730](https://github.com/deviantintegral/flame_connect_ha/commit/32a2730d8a8ddc10d75c3ee680d176751b7e3eb8))
* sort manifest.json keys per hassfest requirements ([#17](https://github.com/deviantintegral/flame_connect_ha/issues/17)) ([897f627](https://github.com/deviantintegral/flame_connect_ha/commit/897f62720168497d3ad882bc28cbf4cfa87c2cbd))
* store timer duration locally instead of writing to API ([1cde429](https://github.com/deviantintegral/flame_connect_ha/commit/1cde429000fe21254dcf05604634b1cf2c21a6a8))
* timer switch sends both status and duration matching TUI behavior ([d9d202b](https://github.com/deviantintegral/flame_connect_ha/commit/d9d202bbed0b7a326b79bfe7231ba0d03ad3c87f))
* use AsyncMock for b2c_login_with_credentials in config flow tests ([c2a6721](https://github.com/deviantintegral/flame_connect_ha/commit/c2a6721313f91413bfeba5a1ebd3aead947cd8fa))
* use default_name for device info to allow user customization ([ae4780a](https://github.com/deviantintegral/flame_connect_ha/commit/ae4780a4bdfa56fdb411d03719535c0bff5f9f23))


### Documentation

* generate initial integration tasks ([8fe714b](https://github.com/deviantintegral/flame_connect_ha/commit/8fe714bffc534cc3b2903502f7a968a6d479b50f))
* rewrite README and AGENTS.md for FlameConnect integration ([498d52a](https://github.com/deviantintegral/flame_connect_ha/commit/498d52a1005a999013e27b0ebbc08b73eaace086))
* update AGENTS.md for flameconnect 0.4.0 and feature-gated entities ([90c648d](https://github.com/deviantintegral/flame_connect_ha/commit/90c648de74443674d114b32896f542e2b7e79070))
