## [0.18.8](https://github.com/lackary/omnihub/compare/v0.18.7...v0.18.8) (2026-12-21)


### Bug Fixes

* **deps:** update non-major updates (patch & minor) ([f623a61](https://github.com/lackary/omnihub/commit/f623a61b7c951fddd744015c969ca5d9b24759ba))

## [0.18.7](https://github.com/lackary/omnihub/compare/v0.18.6...v0.18.7) (2026-12-16)


### Bug Fixes

* **deps:** update non-major updates (patch & minor) ([5341860](https://github.com/lackary/omnihub/commit/5341860fb027d71225fb0e5af3b756c08ebd19ea))

## [0.18.6](https://github.com/lackary/omnihub/compare/v0.18.5...v0.18.6) (2026-11-16)


### Bug Fixes

* **deps:** update non-major updates (patch & minor) ([9bda8a1](https://github.com/lackary/omnihub/commit/9bda8a103c46084b43cfc6158ca746099edd96ff))

## [0.18.5](https://github.com/lackary/omnihub/compare/v0.18.4...v0.18.5) (2026-11-12)


### Bug Fixes

* **deps:** update non-major updates (patch & minor) ([5a94684](https://github.com/lackary/omnihub/commit/5a9468460c41de5b6d96a64f6662200fd7e5b9b0))

## [0.18.4](https://github.com/lackary/omnihub/compare/v0.18.3...v0.18.4) (2026-10-12)


### Bug Fixes

* **ui:** use local state for username edit dialog to prevent text input lag ([e7474c4](https://github.com/lackary/omnihub/commit/e7474c4332c3e6fb231e50b31177d5bb6b631f55))

## [0.18.3](https://github.com/lackary/omnihub/compare/v0.18.2...v0.18.3) (2026-09-14)


### Bug Fixes

* **deps:** update non-major updates (patch & minor) ([bb76269](https://github.com/lackary/omnihub/commit/bb76269b9ed126388694cec02b9f0c36255611b0))

## [0.18.2](https://github.com/lackary/omnihub/compare/v0.18.1...v0.18.2) (2026-09-09)


### Bug Fixes

* **deps:** update major updates ([76b0246](https://github.com/lackary/omnihub/commit/76b024665ebecaf924877507d81d40c0e7a4c77a))

## [0.18.1](https://github.com/lackary/omnihub/compare/v0.18.0...v0.18.1) (2026-09-08)


### Bug Fixes

* **deps:** update non-major updates (patch & minor) ([0b72bd9](https://github.com/lackary/omnihub/commit/0b72bd99eaadb10b353d89914340e00d0ebae570))

# [0.18.0](https://github.com/lackary/omnihub/compare/v0.17.3...v0.18.0) (2026-09-04)


### Bug Fixes

* **ui:** resolve deep link hijacking and implement granular loading feedback ([1a46dab](https://github.com/lackary/omnihub/commit/1a46dab0c97f0b0b7a90955a97376f6121ed445f))
* **ui:** resolve web OAuth2 redirection to Gallery tab ([fe50098](https://github.com/lackary/omnihub/commit/fe50098a92fc87273912120cbf7cb4d9c7b3086a))
* **ui:** update user profile field mapping to match new domain schema ([1ac31fa](https://github.com/lackary/omnihub/commit/1ac31fa1e979800eeb3063de1d2f10edd775a02d))


### Features

* **account:** decouple re-authentication loading state and enhance token synchronization ([81c9b68](https://github.com/lackary/omnihub/commit/81c9b688c2bab6cdffa81e8f3d3260e1de6c0e13))
* **account:** implement account management screens and validation logic ([72a7364](https://github.com/lackary/omnihub/commit/72a736492da02063427eae2cf8d12bf0d27ad437))
* **account:** implement cross-platform Google Sign-In ([cd07b16](https://github.com/lackary/omnihub/commit/cd07b1613e7f35cd3a53c96e9eac75c677d03ec9))
* **account:** implement Google account linking functionality ([6ea31a5](https://github.com/lackary/omnihub/commit/6ea31a520d36db849cdf59357294cc57a76e076a))
* **account:** implement inline validation and improved UX for registration ([7b305d7](https://github.com/lackary/omnihub/commit/7b305d718fd9fa69033bd1113110e1751f94e324))
* **account:** implement secure re-authentication flow and refactor password management ([f657f5e](https://github.com/lackary/omnihub/commit/f657f5e9d05f22a19ee787a3439b7cd8632d1a77)), closes [hi#risk](https://github.com/hi/issues/risk)
* **account:** implement Unsplash account linking functionality ([2506000](https://github.com/lackary/omnihub/commit/25060003a62b65075d249b8a0e74e719e4158100))
* **account:** integrate Firebase and implement authentication features ([2d45a28](https://github.com/lackary/omnihub/commit/2d45a2874e4cf1cb956e34c12dcb33b57f8f28ee))
* **account:** use friendly error messages in Login and Register ViewModels ([95f1f9d](https://github.com/lackary/omnihub/commit/95f1f9d4a4bf9df4f2462ddaf1b83b1d622c7956))
* **auth:** enhance web callback for multi-platform deep linking ([389db64](https://github.com/lackary/omnihub/commit/389db64cb9d5c14367a44738506ec7b1515a65a5))
* **auth:** finalize macOS deep linking for desktop authentication ([e7db43b](https://github.com/lackary/omnihub/commit/e7db43bdd6d527c179ba5902f307b09b89d2c8a9))
* **auth:** implement login screen and MVI structure ([f07c306](https://github.com/lackary/omnihub/commit/f07c306445f824d6aab105007ed1073aef07025b))
* **auth:** implement OAuth popup flow for web and enhance user logging ([3e14ba3](https://github.com/lackary/omnihub/commit/3e14ba32a135f110dab59197f63e550a0ffba3bd))
* **auth:** implement popup-based Unsplash OAuth login with redirect fallback ([28b75e8](https://github.com/lackary/omnihub/commit/28b75e883278aaec341840dafb1b9bdae6b92a26))
* **auth:** implement Unsplash OAuth token persistence and state synchronization ([80db531](https://github.com/lackary/omnihub/commit/80db5312158870e77b44bba5d7bef6135f009435))
* **auth:** initialize Firebase with platform-specific configuration and upgrade SDK versions ([f8a39d8](https://github.com/lackary/omnihub/commit/f8a39d8e698511182986ec552d42952c6f54ad18))
* **auth:** integrate custom firebase extension and refactor config architecture ([dd1198f](https://github.com/lackary/omnihub/commit/dd1198f42b7522d89e6aa0723920d49ac99a944d))
* **auth:** Report Google Sign-In prompt interaction outcomes ([94b1620](https://github.com/lackary/omnihub/commit/94b16209e75f41c4fd66549da46d270765ad6993))
* **desktop:** update Firebase initialization with persistent storage support ([f97524a](https://github.com/lackary/omnihub/commit/f97524ac29f1abb14a343a84f5a149b5d617f85a))
* **firebase:** implement persistent storage for Firebase JVM ([7062bb9](https://github.com/lackary/omnihub/commit/7062bb923b7239fde98d9bffd447521e20bb76b5))
* **register:** implement cross-platform Firebase initialization and add JS support ([f211e35](https://github.com/lackary/omnihub/commit/f211e350cf302e6828093df3bf17407e15f80804))
* **shared:** implement encryption salt and enhance Unsplash token linking ([046acd7](https://github.com/lackary/omnihub/commit/046acd7b207090900546af8778531eaed1b5c8e9))
* **ui:** add account management and refine auth flow ([83bfb9b](https://github.com/lackary/omnihub/commit/83bfb9bcc0d66d12d2d0506c74144e815befb146))
* **ui:** consolidate primary screens into a swipable pager ([aa8a985](https://github.com/lackary/omnihub/commit/aa8a985319d2dbabc0d1018ed84b869613f61988))
* **ui:** implement guest mode and login redirection for account tab ([fdd8fe4](https://github.com/lackary/omnihub/commit/fdd8fe450badc1afb1adb1762ad535c5e8bfed31))
* **ui:** optimize auth navigation flow and user profile visibility ([bcf0220](https://github.com/lackary/omnihub/commit/bcf02204b4733877c89e30b195cdc6de219edb6a))
* **ui:** refine feature screen navigation and photo viewer UI ([1f66ba0](https://github.com/lackary/omnihub/commit/1f66ba06eece76f5fcfaafd49ac3870c8e22adc3))

## [0.17.3](https://github.com/lackary/omnihub/compare/v0.17.2...v0.17.3) (2026-05-29)


### Bug Fixes

* **gallery:** migrate to Sketch 4 to resolve cross-platform crashes ([cd15568](https://github.com/lackary/omnihub/commit/cd15568e6731b04e8a207483a1458be949a7ea9b))

## [0.17.2](https://github.com/lackary/omnihub/compare/v0.17.1...v0.17.2) (2026-05-26)


### Bug Fixes

* **deps:** update non-major updates (patch & minor) ([18da3f9](https://github.com/lackary/omnihub/commit/18da3f95b60c6979ae5ced052217a1ffd4d5b7ef))

## [0.17.1](https://github.com/lackary/omnihub/compare/v0.17.0...v0.17.1) (2026-05-13)


### Bug Fixes

* **deps:** update AndroidX XR libraries and migrate Orbiter API ([903b9f8](https://github.com/lackary/omnihub/commit/903b9f8fcab11529f8a5a996d661611936ccdba2))
* **xr:** update to XR Alpha 11 and refine panel navigation ([4189e40](https://github.com/lackary/omnihub/commit/4189e400b6451fdb80e586c81112357c9eb4cc1c))

# [0.17.0](https://github.com/lackary/omnihub/compare/v0.16.7...v0.17.0) (2026-05-13)


### Bug Fixes

* **xr:** implement surround spatial layout for activity panels ([827d416](https://github.com/lackary/omnihub/commit/827d416ea3b124778cf301435041947b555d8aa4)), closes [hi#fidelity](https://github.com/hi/issues/fidelity)
* **xr:** resolve photo stacking failure by optimizing activity panel reuse ([5fca51c](https://github.com/lackary/omnihub/commit/5fca51ca84f5bc5b43823a968f97e605361254f8))


### Features

* **logging:** integrate Kermit logging across components XR ([1456ef4](https://github.com/lackary/omnihub/commit/1456ef4b73fb96c791c4b97e601c015dd8b55f51))
* **navigation:** implement PhotoNavData and improve PhotoStackActivity intent handling ([bd6a934](https://github.com/lackary/omnihub/commit/bd6a934322b5ddf83b916151ed5a59c31eb02ff3))
* **ui:** implement explicit close actions for main app and user detail panel ([db2a705](https://github.com/lackary/omnihub/commit/db2a7051e7645014b6d48250cac20e5a4c04599e))
* **xr:** centralize navigation management via XrNavigationController ([ae2aa51](https://github.com/lackary/omnihub/commit/ae2aa51a297692860fd70ba045c82095c588826f))
* **xr:** establish navigation infrastructure for User Detail panel ([c7b7a6b](https://github.com/lackary/omnihub/commit/c7b7a6b51a93454f9114c1a7dcade94273e80dcf))
* **xr:** transition to multi-activity architecture for spatial layouts ([7bc84a8](https://github.com/lackary/omnihub/commit/7bc84a8f3c9ab37b604e1b43a0505f0c3bf9ee1b))

## [0.16.7](https://github.com/lackary/omnihub/compare/v0.16.6...v0.16.7) (2026-05-11)


### Bug Fixes

* **deps:** update non-major updates (patch & minor) ([2ba74e9](https://github.com/lackary/omnihub/commit/2ba74e969cdeabb6cde7fbec4875ae9919c7d7e4))

## [0.16.6](https://github.com/lackary/omnihub/compare/v0.16.5...v0.16.6) (2026-04-27)


### Bug Fixes

* **deps:** update non-major updates (patch & minor) ([bcc9293](https://github.com/lackary/omnihub/commit/bcc9293d645154a7ac0a3a8f222879e12aae2299))

## [0.16.5](https://github.com/lackary/omnihub/compare/v0.16.4...v0.16.5) (2026-04-13)


### Bug Fixes

* **deps:** update non-major updates (patch & minor) ([7cc2c9a](https://github.com/lackary/omnihub/commit/7cc2c9aefc925e271ebbd3f38bfe85721eaecb43))

## [0.16.4](https://github.com/lackary/omnihub/compare/v0.16.3...v0.16.4) (2026-04-07)


### Bug Fixes

* **deps:** update non-major updates (patch & minor) ([2e5e615](https://github.com/lackary/omnihub/commit/2e5e615faceddb9250a12afed88481c46f779a8a))

## [0.16.3](https://github.com/lackary/omnihub/compare/v0.16.2...v0.16.3) (2026-03-23)


### Bug Fixes

* **deps:** update non-major updates (patch & minor) ([8ea6726](https://github.com/lackary/omnihub/commit/8ea6726324a1c06e1378af13625c072719ef26ee))

## [0.16.2](https://github.com/lackary/omnihub/compare/v0.16.1...v0.16.2) (2026-03-16)


### Bug Fixes

* **deps:** update non-major updates (patch & minor) ([213b5ae](https://github.com/lackary/omnihub/commit/213b5ae8f407223fc5383876d49a8a0859cf1913))

## [0.16.1](https://github.com/lackary/omnihub/compare/v0.16.0...v0.16.1) (2026-03-13)


### Bug Fixes

* **xr:** resolve spatial panel squashing and clipping in multi-panel layout ([717eff1](https://github.com/lackary/omnihub/commit/717eff12c9bfcec0432c4805f277ce07eb9c5614))

# [0.16.0](https://github.com/lackary/omnihub/compare/v0.15.0...v0.16.0) (2026-03-12)


### Features

* **ui:** add scroll-to-top callback support for gallery components ([941027c](https://github.com/lackary/omnihub/commit/941027c9ab8aea22e0eb9611a951b1e93ab9242b))
* **ui:** comment out News and Stocks services in HomeModel ([a274d55](https://github.com/lackary/omnihub/commit/a274d550cf2aff77ab6229b80f4018bef1f89e58))
* **ui:** extract and unify common top bar actions ([384ff8b](https://github.com/lackary/omnihub/commit/384ff8b2504ddf42bcac3bae7167200f86070801))
* **ui:** handle rate limit errors in PhotoScreen ([c80ac79](https://github.com/lackary/omnihub/commit/c80ac79d7585473e7d376eda63129ef9e2893097))
* **ui:** implement sticky header and nested scrolling for `UserScreen` ([a33020b](https://github.com/lackary/omnihub/commit/a33020be18c18d6102e89b4e8878408cecaa4c12))
* **ui:** improve nested scrolling and header behavior in UserScreen ([a04791b](https://github.com/lackary/omnihub/commit/a04791b72ac44065b4b1a739c0e80fc7e9a62ae5))

# [0.15.0](https://github.com/lackary/omnihub/compare/v0.14.0...v0.15.0) (2026-03-06)


### Features

* **android:** implement XR spatial layout and update entry point ([705f182](https://github.com/lackary/omnihub/commit/705f1826d9a303f7eb722b8c1679bdd3f396d5c8))
* **compose:** implement photo stack and spatial layout improvements for XR ([ea3e698](https://github.com/lackary/omnihub/commit/ea3e6983bf1d6552dc9def85801186f1b033229e))
* **compose:** refactor spatial layout to use SpatialCurvedRow ([7c831d8](https://github.com/lackary/omnihub/commit/7c831d8b17cb44eb8b2a09ca4b77219839a23e2b))
* **ui:** extract smart navigation logic to a dedicated extension file ([530641f](https://github.com/lackary/omnihub/commit/530641fc05c3393d27b213455276bff8182096c9))
* **ui:** implement multiplatform AppEntry and add XR support for Android ([7f03f83](https://github.com/lackary/omnihub/commit/7f03f830e0a781ca1976a27303831a6f619e9ccd))
* **ui:** implement unified XR navigation with support for user profiles ([4a222d0](https://github.com/lackary/omnihub/commit/4a222d0ce259af9f25104ad5a2df0844bb4359b5))
* **ui:** implement XR navigation override for photo details ([3a016cf](https://github.com/lackary/omnihub/commit/3a016cf2e1831e7ea672790c8858df23ac547820))
* **ui:** implement XR navigation support in UserScreen ([d124b57](https://github.com/lackary/omnihub/commit/d124b572797eadff2418be000821c435001c6434))
* **ui:** refine XR spatial layout positioning and depth logic ([c5e0d2d](https://github.com/lackary/omnihub/commit/c5e0d2d23e6426c39a286e8f6b393f72999890da))
* **ui:** support XR navigation for user clicks in GalleryScreen ([88aa6e5](https://github.com/lackary/omnihub/commit/88aa6e5b80dd80923cfb26da3cf30881a8377fd4))
* **ui:** update gallery navigation to include aspect ratio and support XR overrides ([1c4e87e](https://github.com/lackary/omnihub/commit/1c4e87e5bab6507dff330ec21f3d19d32517d1a5))

# [0.14.0](https://github.com/lackary/omnihub/compare/v0.13.1...v0.14.0) (2026-02-10)


### Bug Fixes

* **android:** set MainActivity launchMode to singleTask ([bd3263c](https://github.com/lackary/omnihub/commit/bd3263c86e36a4ff87c91bb6d9d7ff3a17830b95))


### Features

* **gallery:** implement error monitoring and enhanced debug logging ([1fb8b15](https://github.com/lackary/omnihub/commit/1fb8b15f47edb8de78f656b2ead5380d0c1be203))
* **logging:** implement centralized logging system and refactor DI initialization ([1c8b12e](https://github.com/lackary/omnihub/commit/1c8b12eaf41013a83d3da7f99295bcaabc336857))
* **utils:** refactor `UnsplashLinks` to use dynamic environment constants and add logging ([0785838](https://github.com/lackary/omnihub/commit/07858384bf94e5997d9aba24d7650b37eb39dcd5))

## [0.13.1](https://github.com/lackary/omnihub/compare/v0.13.0...v0.13.1) (2026-01-19)


### Bug Fixes

* **gallery:** update data models for null safety and improve mapping ([59dd598](https://github.com/lackary/omnihub/commit/59dd598dcf985e214041efa35dcab933cff45b77))

# [0.13.0](https://github.com/lackary/omnihub/compare/v0.12.0...v0.13.0) (2026-01-17)


### Bug Fixes

* **auth:** resolve race condition by using reactive deep link handling ([32637de](https://github.com/lackary/omnihub/commit/32637de62532fd25af63a9d95dfe679a96a10def))
* **build:** add fallback for Unsplash secret key in BuildKonfig ([1166992](https://github.com/lackary/omnihub/commit/116699244d01abc304aa83ae7149b97f797fce97))


### Features

* **auth:** implement cross-platform OAuth2 login flow ([030484a](https://github.com/lackary/omnihub/commit/030484a53d1d71682b4157c23c6aecc342d3f06f))
* **auth:** implement static OAuth callback page and deployment workflow ([202ff8e](https://github.com/lackary/omnihub/commit/202ff8e6167523a3f8f1a4468e77e5a8ea9bc577))
* **auth:** implement Unsplash OAuth authentication and deep linking ([c3beb0d](https://github.com/lackary/omnihub/commit/c3beb0d223294629f92bef0601f9947bcb04c632))
* **ios:** implement deep link handling ([8688d02](https://github.com/lackary/omnihub/commit/8688d025c203575af2f2825709dca66cc5ee4fdc))

# [0.12.0](https://github.com/lackary/omnihub/compare/v0.11.0...v0.12.0) (2026-01-13)


### Features

* **gallery:** unify data models and add comprehensive Compose previews ([5ba6488](https://github.com/lackary/omnihub/commit/5ba648852c857ec93cdac06d1e5149b84a0b5359))
* **ui:** implement custom navigation transitions for features ([3f681eb](https://github.com/lackary/omnihub/commit/3f681ebeae2e3a2d7d6419b28df06c98e57af118))
* **ui:** implement Snackbar support and centralized navigation handling ([ab593ec](https://github.com/lackary/omnihub/commit/ab593ecd479611b45c5662393f4233b8156e2f59))

# [0.11.0](https://github.com/lackary/omnihub/compare/v0.10.0...v0.11.0) (2026-01-12)


### Features

* **gallery:** add Unsplash external linking and cover attribution for Topics ([1ff49bc](https://github.com/lackary/omnihub/commit/1ff49bc5123b5421a5c94dd73fa14f0c06562558))
* **gallery:** implement clickable user attribution in Gallery screen ([e5d718b](https://github.com/lackary/omnihub/commit/e5d718b55d7a106cab657d418e61aa3076089feb))
* **gallery:** implement Unsplash attribution and external links ([ffd1814](https://github.com/lackary/omnihub/commit/ffd1814fa877ac735f162b796eded732a247d766))
* **gallery:** implement Unsplash attribution links and centralized utility ([b029a72](https://github.com/lackary/omnihub/commit/b029a72c641879e0d1544084e11ab2ae614a4228))
* **navigation:** implement smart navigation to prevent backstack loops ([b75afe2](https://github.com/lackary/omnihub/commit/b75afe2e4a2b1fc273f0dd49098bcba353c6e018))

# [0.10.0](https://github.com/lackary/omnihub/compare/v0.9.0...v0.10.0) (2026-01-11)


### Features

* **gallery:** enhance photo attribution and metadata display ([bb6ea59](https://github.com/lackary/omnihub/commit/bb6ea59b47c16a9c3ef5f54ecbb90dab970ad3e3))
* **gallery:** implement tabbed layout and paginated content for User Profile ([42f0d24](https://github.com/lackary/omnihub/commit/42f0d24e086c539ecd270f9dbd2e5b14c3a4daf4))
* **gallery:** implement user profile navigation and display real names ([bf3eac9](https://github.com/lackary/omnihub/commit/bf3eac98df09a84c46aeb181363ec7f9ea36e0ed))
* **gallery:** implement user profile screen and navigation ([78ad678](https://github.com/lackary/omnihub/commit/78ad678b449dba8fb5b855f96e98a9114c322376))

# [0.9.0](https://github.com/lackary/omnihub/compare/v0.8.0...v0.9.0) (2026-01-09)


### Features

* **gallery:** adjust TopicScreen grid layout and padding ([6386716](https://github.com/lackary/omnihub/commit/6386716d57ed7c2e24cca76fafef4e149542b961))
* **gallery:** implement Topic detail screen and navigation ([383c680](https://github.com/lackary/omnihub/commit/383c68025a41ee3a0b99f200054010b2352a7cb8))
* **gallery:** update collection screen text and visibility ([66efb01](https://github.com/lackary/omnihub/commit/66efb0171222758c6af13bc04c8a977f8dc44ca2))

# [0.8.0](https://github.com/lackary/omnihub/compare/v0.7.0...v0.8.0) (2026-01-08)


### Features

* **gallery:** implement collection detail screen and navigation ([f0da963](https://github.com/lackary/omnihub/commit/f0da963b3886a5b6dec9b2d46a0820086f8d9805))
* **gallery:** pass collection title in navigation and refine details UI ([5ba8e37](https://github.com/lackary/omnihub/commit/5ba8e37a494ddde27ca455b0e914d25a512b8c58))
* **gallery:** propagate shared transition scopes to collection details ([725a690](https://github.com/lackary/omnihub/commit/725a690cd1bda968579211f3176065e4f7c0a876))

# [0.7.0](https://github.com/lackary/omnihub/compare/v0.6.0...v0.7.0) (2026-01-07)


### Bug Fixes

* **gallery:** prevent duplicate items during pagination ([29f572e](https://github.com/lackary/omnihub/commit/29f572e34291c30f94882d0cdf3bd3dcd70b94dd))
* **gallery:** support adaptive alignment in PhotoMetadataOverlay ([f977e60](https://github.com/lackary/omnihub/commit/f977e60789e58c92e3b779d44d46760ec418239c))
* **ui:** adjust bottom bar padding handling in PhotoScreen ([ccb5d91](https://github.com/lackary/omnihub/commit/ccb5d9154a57e688ebdb236f7c0aa9960ee93f59))
* **ui:** improve PhotoDetail immersion and system bar handling ([db18fd7](https://github.com/lackary/omnihub/commit/db18fd75712c2c5671753936ff101d73d27df873))


### Features

* **gallery:** enhance photo detail UI with metadata and statistics ([f6acb3c](https://github.com/lackary/omnihub/commit/f6acb3cabd752d8a7bbe2c324bead734a377957e))
* **gallery:** enhance PhotoOverlay UI with animations and gradient layout ([fc2f548](https://github.com/lackary/omnihub/commit/fc2f548adec18f167960d179519dccbf5ac52571))
* **gallery:** implement photo detail screen and shared element transitions ([608ee2f](https://github.com/lackary/omnihub/commit/608ee2f22363457ca9aced4991b2ced7bdca44e6)), closes [hi#resolution](https://github.com/hi/issues/resolution)
* **gallery:** implement relative time display and update photo info ([7dbb467](https://github.com/lackary/omnihub/commit/7dbb46746abe94db5a330a0054a4a73bdc228106))
* **ui:** implement adaptive layout for photo details and rename file ([e5f15cb](https://github.com/lackary/omnihub/commit/e5f15cb6e7ba5df7a223cc5485f1dcfdb68c88a6))

# [0.6.0](https://github.com/lackary/omnihub/compare/v0.5.0...v0.6.0) (2026-01-05)


### Features

* **desktop:** configure initial window state and dimensions ([af49408](https://github.com/lackary/omnihub/commit/af4940892bd2aa5c294a4ac933254e09a45124ba))
* **gallery:** implement image carousel for collection previews ([0333bff](https://github.com/lackary/omnihub/commit/0333bffbb5e597fb67a8d4c629a1a78f86ac871b))

# [0.5.0](https://github.com/lackary/omnihub/compare/v0.4.0...v0.5.0) (2025-12-30)


### Bug Fixes

* **gallery:** correct refresh state check for progress indicator ([439b30a](https://github.com/lackary/omnihub/commit/439b30a4102d90aa15e3a2e3b6307fb270b62a41))
* **ui:** add preview placeholder for AsyncImage in GalleryScreen ([33ee62b](https://github.com/lackary/omnihub/commit/33ee62bc017ebc3f6dadc2efb1c57b27d2a65193))


### Features

* **config:** add Unsplash API access key configuration via BuildKonfig ([3755e06](https://github.com/lackary/omnihub/commit/3755e06ebb7b9d3105ded1e7e6767523746f3ff9))
* **gallery:** add blurhash placeholders and dynamic aspect ratios ([69d6ef6](https://github.com/lackary/omnihub/commit/69d6ef665c042ecfb8455c8c92d206cd78e54c4c))
* **gallery:** enhance GalleryCard UI and unify display models ([6e032fc](https://github.com/lackary/omnihub/commit/6e032fc3eccec17d40b6963126d83f7822927448))
* **gallery:** grid layout for topics and optimized pagination ([54822f2](https://github.com/lackary/omnihub/commit/54822f229993a06b6382f549a861d8a93058034b))
* **gallery:** implement independent refresh/loading states for tabs ([6f9d2ef](https://github.com/lackary/omnihub/commit/6f9d2efee42aa4cb0b65fe5acd54f0f60c2dd7db))
* **gallery:** integrate Unsplash API with pagination and infinite scrolling ([0b254ee](https://github.com/lackary/omnihub/commit/0b254ee32a26f5f954bd411443977f18c635b1a4))
* **gallery:** refactor components and improve desktop refresh UX ([91b2e28](https://github.com/lackary/omnihub/commit/91b2e28b59a4360ef6ea21fafeffb2b5b4c5fdcf))
* **ui:** extract string resources and refine top app bar styling ([0f55a07](https://github.com/lackary/omnihub/commit/0f55a078ba03b350058ea8adad0e1f570e85ecfc))
* **ui:** migrate gallery to adaptive staggered grid layout ([fdfb52a](https://github.com/lackary/omnihub/commit/fdfb52ab587e0a2596e61b29f7fedb6788c5a520))
* **ui:** migrate to NavigationSuiteScaffold for adaptive layout ([e07fca3](https://github.com/lackary/omnihub/commit/e07fca379d2b39edb3cf327fa880414dd1bbc7ba))

# [0.4.0](https://github.com/lackary/omnihub/compare/v0.3.0...v0.4.0) (2025-12-19)


### Bug Fixes

* **ui:** adjust NavHost padding strategy and rename Photos to Gallery ([6596f2a](https://github.com/lackary/omnihub/commit/6596f2aa690a12737bf397dc6960176966b3ce5e))


### Features

* **gallery:** add initial Gallery screen with tabbed layout ([8bcdab7](https://github.com/lackary/omnihub/commit/8bcdab787a7f9331959dc2f61817e6c84b7a9d38))
* **gallery:** implement MVI architecture and integrate Koin and Coil ([c6bd70a](https://github.com/lackary/omnihub/commit/c6bd70a9ba6efe1143c47b0082eee682feb038fa))

# [0.3.0](https://github.com/lackary/omnihub/compare/v0.2.0...v0.3.0) (2025-12-16)


### Features

* **ui:** update VersionFooter to include build number ([d51022f](https://github.com/lackary/omnihub/commit/d51022f5068c4239f93579f77a2a23241f3d7769))
* **ui:** use generated APP_VERSION in AccountScreen ([a3d7f6e](https://github.com/lackary/omnihub/commit/a3d7f6e4303a3af3fded5d453f90b31eabe0cc9a))

# [0.2.0](https://github.com/lackary/omnihub/compare/v0.1.0...v0.2.0) (2025-12-14)


### Features

* **ui:** add JetBrains Compose previews for Home and Account screens ([6cad46f](https://github.com/lackary/omnihub/commit/6cad46f76c0080d98d6551e57113c39d127ab6a4))
* **ui:** implement core navigation and home screen structure ([8d3e90a](https://github.com/lackary/omnihub/commit/8d3e90a4ce06dac64c68b92fad3ff2b96e90e1ac))
* **ui:** implement initial Account screen with version footer ([17d7e90](https://github.com/lackary/omnihub/commit/17d7e9094af0b3a89be56793423e3cc3a6d7c060))
* **ui:** update TopAppBar title on HomeScreen ([c3e43a5](https://github.com/lackary/omnihub/commit/c3e43a526cea6a99e8826cd96ac7efa75bcd58c3))
